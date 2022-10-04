> Handles streams of block data, acting upon task requirements at the appropriate schedule or event

## Contexts
There are 3 main contexts the agent provides:
1. **Providers**: Configuration & connection handler for protocol clients
2. **Streams**: Maintains block height and dispatches messages to unified streams
3. **Actions**: Extendable functionality that is triggered by certain message types found on a stream

<img src="https://user-images.githubusercontent.com/2633184/193942321-c6dba2f7-a369-4e1e-be04-157affc1f37e.jpg" width="500px" />

### Providers
There are 2 types of provider setups:
1. **External Provider**: Remote TCP bound connections for RPC, gRPC & websocket
2. **Local Provider**: Local fully sync'd node, allowing connections for RPC, gRPC & websocket

**Provider Handler** is responsible for:
* Connection/Status
* Block Height / Latest Known State
* Websocket / Polling logic for maintaining known state

### Streams
The stream handler is responsible for traffic control across 1 or multiple providers to maintain knowledge about highest block height. It also only publishes messages at the earliest known incident of new data, never re-producing duplicated data/state.

#### Core Stream Messages:
* **Block Height** - Anytime a "new" blockheight is observed from any of the providers
* **Heartbeat Confirmed** - [Optional] Interval based, produced every X seconds (30s?) as long as there have been new block heights seen within X seconds

#### Stream Cache
Internal stream cache will track provider + block height (or other data as needed) in an order Set. Garbage collection will be harsh, keeping no more than 100 item history.

### Actions
The action flow starts every time a new Block Height message comes in from the stream. This can be thought of as a child process that starts and continues until all tasks have been completed before closing.

Logic flow can be seen by the following diagram:

<img src="https://user-images.githubusercontent.com/2633184/193942442-fd55f3dd-3d7a-4314-8e69-b09ed0464218.jpg" width="500px" />

#### Logic Tree:
1. Query: "Has Tasks"
	1. **Nopes**: Return, Idle until next block
	2. **Yass**!: Go to parallel execution flow
2. Parallel Execute
	1. **Simulate**: Used mostly for **rules** tasks, attempt to simulate the **proxy_call** task execution to get the returned Gas estimate needed for signing. See TC for discussion on how gas can vary based on how packed the task actions can be, producing higher gas costs. Utilize gas multiplier to accomodate variance (default should be 1.5x simulated gas).
	2. **Sign**: Load the agent wallet, sign the **proxy_call** transaction
	3. **Submit**: Send signed transaction to the priority provider. Outdated providers will cause interruption/failure of transactions.
3. Error Handling
	1. **Out of Gas**: Re-attempt signing transaction, but with 0.5 Gas more than previous attempt
	2. **RPC Error**: Re-attempt same signed transaction, but with a different provider. Provider **MUST** be at valid block height!
	3. **Out of Funds**: Stop agent, send alert notification (and also stop network active heartbeat)
	4. **No Tasks:** Wait for next block (not necessarily an error, but if caught during error stack, handle appropriately)
	5. **Unknown Err:** If possible wait for next block, log output to a timestamped file, kill/die process if severe error.

### Alerts
Heartbeat alerts are needed to keep the operator in sync with operations of agent.

<img src="https://user-images.githubusercontent.com/2633184/193942478-4de472d5-963a-46b8-8b23-f170a43d5f5a.jpg" width="500px" />

Configurations:
* Heartbeat HTTPS Urls
	* `NETWORK_ACTIVE` ::  
	* `TASKS_EXECUTED` :: [OPTIONAL]
* Heartbeat active boolean (in case this is a local dev/debugging, default to inactive)

Questions requiring alerts:
1. Is the service online? (Simple crontab GET request)
2. Is the network connected & active?
3. Are task(s) being executed?

**For #2**:
A trigger that gets called within X seconds to uphold the uptime SLA. See **Heartbeat Confirmed** in core stream messages above.

**For #3:**
An endpoint for helping croncat team confirm ongoing tasks are processing, triggers after successful task(s) executed & task hash exists. Configured with `TASKS_EXECUTED`



----

### Further discussion items:
1. Rules execution
2. Notification(s) processing
3. Sandboxed Lambdas


