Written by [mcrakhman](https://github.com/mcrakhman) in the scope of [this issue](https://github.com/replica-io/replica-io/issues/81).

## Overview
### General flow
In a nutshell, **Fluence** is a general-purpose function-addressable peer-to-peer computing system without centralised coordination. The computation is executed via programs written in **Aqua** language. Aqua language compiles to Aqua Intermediate Representation (**AIR**). 

Each peer has:
- **AquaVM** - a virtual machine that executes the AIR
- **Marine** - a WebAssembly runtime that executes services which are called through AIR.

**Execution flow**:
- Aqua program determines which peers execute which code (i.e. WASM programs, see example below). 
- Aqua is compiled to an AIR.
- AIR is packaged in **Particle** - a packet containing the code and the results of previous computations. Particles are CRDTs, they accumulate all the computation results along the way. Particles also contain signatures of the peers which prove that they executed the computation.  
- AIR is executed on AquaVM.
- AquaVM calls Marine WASM modules and gathers the results of computation.
- After the end of the computation peer pushes the Particle to the other peer indicated in the Aqua program.

Fluence uses **data push** model meaning that it is the responsibility of the peer to push the data in accordance with the order of operations determined by the Aqua program.

Networking is done through `libp2p`.

### Service discovery
Fluence has a mechanism of querying services without knowing particular peer id or service id. This is done through **Registry**. Each peer in Fluence network contains a Registry module, which is available through Marine runtime. The Registry is a distributed hash table, which contains **Resources**. A Resource is a group of services or peers united by some common feature (basically a key = resource id). 

Here is a whole flow related to resources: https://github.com/fluencelabs/registry/blob/main/INSTALL.md
### Key repositories
#### Cli tool (contains all the tools needed to work with fluence)
https://github.com/fluencelabs/cli 
#### Aqua compiler
https://github.com/fluencelabs/aqua 
#### AquaVM
https://github.com/fluencelabs/aquavm 
#### Marine
https://github.com/fluencelabs/marine 
#### Nox (standard node implementation)
https://github.com/fluencelabs/nox 
#### Registry (service discovery)
https://github.com/fluencelabs/registry 
## Aqua Example
Example repo: https://github.com/fluencelabs/examples/tree/main/aqua-examples/decentralized-blockchain-gateway. Bear in mind that this was done with older versions of the tooling.
Video: https://www.youtube.com/watch?v=YrNW_jMjIXg

Here our peer (execution peer) pushes the Particle with AIR to several other peers, they execute a query, and then they push the results back to our peer. We join the results and return them to the caller.

```
data FunctionAddress:
  peer_id: string
  service_id: string

data ProviderInfo:
  name: string
  url: string

service MultiProviderQuery("service-id"):
  get_block_number(provider: ProviderInfo) -> EVMResult

func get_block_heights(providers: []ProviderInfo, addrs: []FunctionAddress) -> []EVMResult:
  result: *EVMResult

  n <- ProviderInfoOp.array_length(providers)
  m <- FuncAddrOp.array_length(addrs)

  if n > 0:
    for addr <- addrs par:
      on addr.peer_id:
        MultiProviderQuery addr.service_id
        for provider <- providers:
          result <- MultiProviderQuery.get_block_number(provider)
    join result[n*m-1]
  <- result
```

### AIR
For example this is how

```
for provider ← providers:
  result ← MultiProviderQuery.get_block_number(provider) 
```

is represented in AIR

```
...
(fold -providers-arg- provider-0
  (seq
    (seq
      (call addr-0.$.peer_id (addr-0.$.service_id "get_block_number") [provider-0] ret-1)
      (ap ret-1 $result)
    )
    (next provider-0)
  )
  (null)
)
...
```

### Marine

This is the method `get_block_number` which is loaded into respective peers' runtime, which was referenced in AIR.

```#[marine]
 fn get_block_number(provider: ProviderInfo) -> EVMResult {
     let method = "eth_blockNumber";
     let params: Vec<String> = vec![];
     let url = provider.url;

     let data = RpcData::new(method.to_owned(), params);
     let data = serde_json::to_string(&data).unwrap();

     let curl_cmd = curl_cmd_builder(url, data);
     let response = get_curl_response(curl_cmd);

     if response.error.is_none() {
         let raw_response = response.result.unwrap();
         let block_height = u64::from_str_radix(raw_response.trim_start_matches("0x"), 16);

         let result = match block_height {
             Ok(r) => {
                 let j_res = serde_json::json!({ "block-height": r });
                 EVMResult {
                     provider: provider.name,
                     stdout: j_res.to_string(),
                     stderr: "".to_owned(),
                 }
             }
             Err(e) => {
                 let err = format!("unable to convert {} to u64 with error {}", raw_response, e);
                 EVMResult {
                     provider: provider.name,
                     stdout: "".to_owned(),
                     stderr: err,
                 }
             }
         };
         return result;
     }

     EVMResult {
         provider: provider.name,
         stdout: "".to_owned(),
         stderr: serde_json::to_string(&response.error).unwrap(),
     }
 }
```

## Key points

The most interesting and relevant points from this exploration:

- **Distributed interaction as a single program**: one program describes the whole interaction, stating explicitly which peer performs each step, so the overall flow is visible in one place rather than scattered across the code of individual peers.
- **Coordination separate from computation**: a small dedicated language expresses only where, in what order, and with what parallelism operations run; the operations themselves are isolated modules that it merely calls.
- **Program travels with its state**: each message carries both the program and the results obtained so far; a peer executes its part and passes the updated message on, so no central coordinator has to drive the execution.
- **Mergeable execution state**: the results accumulated during a distributed execution form a CRDT, so the states of branches executed concurrently on different peers can be combined without additional coordination.
- **Waiting for results, not for branches**: parallel branches add their results to a shared collection, and synchronization is expressed as waiting until the collection holds enough of them, rather than as joining particular branches.
- **Self-certifying execution history**: peers sign the results they contribute to the execution state, so the state itself proves who executed what.
