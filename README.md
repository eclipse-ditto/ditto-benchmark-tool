# Eclipse Ditto Load Tool

Benchmark tests for [Eclipse Ditto](https://github.com/eclipse-ditto/ditto), based on the
[Artillery](https://github.com/artilleryio/artillery) framework (licensed under MPL 2.0).

## Features

- **TypeScript**: Full TypeScript implementation with type safety and compile-time checking
- **Multi-Channel Architecture**: Support for HTTP, WebSocket (Twin/Live), and Kafka channels
- **Eclipse Ditto JavaScript Client**: Uses the official Ditto Node.js client for HTTP and WebSocket operations
- **KafkaJS**: Kafka client for Kafka operations
- **Scenario-based Testing**: Run individual or multiple scenarios (warmup, readThings, searchThings, modifyThings, deviceLiveMessages)

## Prerequisites

- Node.js 22.13+ and npm (required by Artillery)
- Running Eclipse Ditto instance, e.g. installed with the
  [Ditto Helm chart](https://github.com/eclipse-ditto/ditto/tree/master/deployment/helm/ditto)
  (sample values: [ditto-helm-values.yaml](ditto-helm-values.yaml))
- Running Kafka cluster with topic deletion enabled
- Running Monster Mock (MMock) instance for HTTP push endpoints (config included in [kubernetes/](kubernetes/) and [mmock/](mmock/))

## Installation

```bash
cd artillery-test/
npm install
npm run build
```

## Configuration

Configuration is done via a YAML file ([config.yml](artillery-test/config.yml)) with optional environment variable overrides.

### YAML Configuration (Recommended)

Create or edit the default provided `config.yml` in the artillery-test directory.

### Custom Config Path

By default, the tool looks for `./config.yml`. Use the `CONFIG_PATH` environment variable to specify a different path:

```bash
CONFIG_PATH=/path/to/my-config.yml npm run test
```

### Environment Variable Overrides

Most YAML config values can be overridden with environment variables. See [test.env](artillery-test/test.env)
for examples. The file is not loaded automatically; to use it, run this in `artillery-test/`:

```bash
set -a; source ./test.env; set +a
npm run test
```

Or override individual values:

```bash
# Uses config.yml, with these values overridden
export THINGS_COUNT=5000
export ARTILLERY_ARRIVAL_RATE=1000
# export ...
npm run test
```

**Key Environment Variables:**

| Variable | Description |
|----------|-------------|
| `CONFIG_PATH` | Path to YAML config file (default: `./config.yml`) |
| `DITTO_BASE_URI` | Ditto API base URL |
| `THINGS_COUNT` | Number of things to create/use |
| `CREATE_THINGS` | Set to "1" to create things before test |
| `DELETE_THINGS` | Set to "1" to delete things after test |
| `DELETE_DITTO_CONNECTIONS` | Set to "1" to delete the connections created by the test run |
| `DELETE_CREATE_UPDATE_THING_TOPICS` | Set to "1" to delete the Kafka topics during cleanup |
| `KAFKA_BOOTSTRAP_SERVERS` | Kafka broker addresses |
| `ARTILLERY_DURATION` | Test phase duration (e.g., "45s") |
| `ARTILLERY_ARRIVAL_RATE` | New virtual users (VUs) per second, each runs one scenario once |
| `SCENARIOS_TO_RUN` | Comma-separated scenarios to enable, all others are disabled |
| `RUN_WARMUP` | Set to "1" to enable warmup phase |
| `DEBUG_LOGGING` | Enables debug logging when set to any value, including "0". Unset it to disable |
| `CLEANUP_ONLY` | Set to "1" to only run cleanup (no test scenarios) |

### Scenario Configuration

Each scenario can be enabled/disabled and configured with channel weights:

```yaml
scenarios:
  - name: readThings
    enabled: true            # Enable this scenario
    timeout: 10              # Timeout in seconds
    channels:
      - name: http
        weight: 1            # Weight for HTTP channel
  - name: modifyThings
    enabled: true
    channels:                # All three channels enabled
      - name: http
        weight: 1
      - name: websocketTwin
        weight: 1
      - name: kafka
        weight: 1
  - name: searchThings
    enabled: false           # Disabled scenario
    channels: []
```

**Channel weight** is the Artillery weight of each scenario and channel combination. Artillery uses the weights of all
enabled combinations, across all scenarios, to choose which one each VU runs. A weight of 0 disables that channel.

Weights can be overridden with `<SCENARIO>_<CHANNEL>_WEIGHT`, e.g. `MODIFY_THINGS_WEBSOCKET_TWIN_WEIGHT=2`. This only
works for channels listed in the configuration.

### Channel Capabilities

**Available Channels:**
- `http` - Standard HTTP REST API (supports all operations)
- `websocketTwin` - WebSocket twin channel (currently supports: modifyThing only)
- `websocketLive` - WebSocket live channel (currently supports: sendLiveMessage)
- `kafka` - Kafka messaging (supports: modifyThing only)

**Channel Capabilities Matrix:**

| Operation | http | websocketTwin | websocketLive | kafka |
|-----------|------|----------------|----------------|-------|
| getThing | Yes | No | No | No |
| getThingsBatch | Yes | No | No | No |
| searchThings | Yes | No | No | No |
| modifyThing | Yes | Yes | No | Yes |
| sendLiveMessage | Yes | No | Yes | No |

**Automatic Validation:**

The Artillery configuration generator automatically validates scenario+channel combinations and skips incompatible pairs. For example:
- `readThings_websocketTwin` is skipped (Twin channel only supports modifyThing)
- `searchThings_websocketTwin` is skipped (WebSocket doesn't support search)
- `readThings_kafka` is skipped (Kafka doesn't support read operations)

## Architecture

**Usage Pattern:**

```typescript
import { HttpChannel } from '../channels/http-channel';
import { WebSocketChannel } from '../channels/websocket-channel';
import { CHANNEL_HTTP, CHANNEL_WEBSOCKET_LIVE } from '../config';
import { LiveMessenger } from '../interfaces';

// Simple scenarios hardcode HTTP
const httpChannel = new HttpChannel();
await httpChannel.getThing({ thingId: 'org.eclipse.ditto:test-thing-1' });

// Multi-channel scenarios use switch routing
let channelClient: LiveMessenger;

switch (channelType) {
    case CHANNEL_HTTP:
        channelClient = new HttpChannel();
        break;
    case CHANNEL_WEBSOCKET_LIVE:
        const wsChannel = WebSocketChannel.getInstance();
        await wsChannel.getLiveClient();
        channelClient = wsChannel;
        break;
    default:
        throw new Error(`Unsupported channel: ${channelType}`);
}

await channelClient.sendLiveMessage({ thingId, subject, payload });
```

### Artillery Lifecycle

1. **Before Hook** (runs once, not in VU context):
   - `beforeTest()`: Check that Ditto is available, create connections and things
   - `runWarmupIfEnabled()`: If enabled, pre-cache things by reading them in batches

2. **VU Execution** (each VU runs scenarios):
   - Multiple VUs can spawn based on Artillery's `arrivalRate` configuration
   - Each VU executes one enabled scenario and channel combination, chosen by weight

3. **After Hook** (runs once after all VUs complete):
   - `afterTest()`: Clean up things, connections, and Kafka topics

## Running the load test

```bash
# Run all configured scenarios
npm run test

# Run specific scenarios
SCENARIOS_TO_RUN="readThings,searchThings" npm run test
```

## Cleaning Up Residual Test Data

If a test run is interrupted or fails, residual data (things, connections, Kafka topics) may remain. Use cleanup-only mode to remove this data.

Cleanup-only mode uses the same configuration as a test run. Use the same thing settings (count, start index, ID template
and namespace) and Kafka topic names as the run you are cleaning up. It deletes:

- **Things and their policies**, if `things.deleteAfterTest` / `DELETE_THINGS` is enabled
- **Connections**, if `connections.deleteAfterTest` / `DELETE_DITTO_CONNECTIONS` is enabled, but only those whose IDs are
  provided. The IDs are logged when the connections are created
- **Kafka topics**, if `connections.kafka.topics.createUpdateThing.deleteAfterTest` /
  `DELETE_CREATE_UPDATE_THING_TOPICS` is enabled

### Quick Cleanup

```bash
# Delete things and Kafka topics (add the connection IDs to also delete connections)
CLEANUP_ONLY=1 DELETE_THINGS=1 DELETE_CREATE_UPDATE_THING_TOPICS=1 npm run test
```

### Selective Cleanup

```bash
# Delete only things (not connections or topics)
CLEANUP_ONLY=1 \
  DELETE_THINGS=1 \
  DELETE_DITTO_CONNECTIONS=0 \
  DELETE_CREATE_UPDATE_THING_TOPICS=0 \
  npm run test

# Delete only connections
CLEANUP_ONLY=1 \
  DELETE_THINGS=0 \
  DELETE_DITTO_CONNECTIONS=1 \
  DELETE_CREATE_UPDATE_THING_TOPICS=0 \
  KAFKA_SOURCE_CONNECTION_ID="<uuid>" \
  KAFKA_TARGET_CONNECTION_ID="<uuid>" \
  HTTP_PUSH_CONNECTION_ID="<uuid>" \
  npm run test
```

### Automatic Cleanup Instructions

If cleanup fails during a test run, the tool will print manual cleanup instructions with the exact configuration needed to retry cleanup.

## Scenarios description

### warmup
Pre-caches things by reading them in batches, until all are read or the maximum duration is reached. Runs in the `before` hook.
It is enabled with `warmup.enabled` or `RUN_WARMUP=1`, not with `SCENARIOS_TO_RUN`.

**Configuration:**
- `THINGS_WARMUP_MAX_DURATION`: Maximum duration (e.g., "60s")
- `THINGS_WARMUP_BATCH_SIZE`: Batch size for warmup

### readThings
Reads random things via HTTP GET.

### searchThings
Searches for random things by thing ID via Ditto search API.

### modifyThings
Modifies random things via configured channel (HTTP, WebSocket(twin), or Kafka).

### deviceLiveMessages
Sends live messages to random things via HTTP or WebSocket(live).

## File Structure

Paths are relative to [artillery-test/](artillery-test/).

### Core TypeScript Files
- `artillery.ts`: Dynamic Artillery configuration generator with validation
- `processor.ts`: Main processor with lifecycle hooks and scenario functions

### Channel Implementations (`channels/`)
- `http-channel.ts`: HTTP channel
- `websocket-channel.ts`: WebSocket channel
- `kafka-channel.ts`: Kafka channel

### Scenario Files (`scenarios/`)
- `warmup-scenario.ts`: warmup scenario
- `read-things-scenario.ts`: readThings scenario
- `search-things-scenario.ts`: searchThings scenario
- `modify-things-scenario.ts`: modifyThings scenario
- `device-live-messages-scenario.ts`: deviceLiveMessages scenario

## Adding a New Scenario

To add a new scenario (e.g., `deleteThing`), follow these steps (paths are relative to [artillery-test/](artillery-test/)):

### 1. Define the scenario name (`config/scenarios-config.ts`)

```typescript
// Add constant
export const DELETE_THING = 'deleteThing';

// Add to ScenarioName type
export type ScenarioName =
  | typeof READ_THINGS
  | typeof DELETE_THING  // Add here
  | ...;

// Add default config in getDefaultScenariosConfig()
{
    name: DELETE_THING,
    enabled: false,
    channels: [],
    timeout: DEFAULT_SCENARIO_TIMEOUT
}
```

### 2. Create scenario file (`scenarios/delete-thing-scenario.ts`)

```typescript
import { Scenario } from '../interfaces';
import { getConfig, OPERATION_DELETE_THING } from '../common';
import { executeWithMetrics } from './scenario-utils';
import { HttpChannel } from '../channels/http-channel';
import { getRandomThingId } from '../config';

export const deleteThingScenario: Scenario = {
    async execute(context: any, events: any): Promise<void> {
        const channelClient = new HttpChannel();
        const thingId = getRandomThingId(getConfig());

        await executeWithMetrics(
            () => channelClient.deleteThing({ thingId }),
            OPERATION_DELETE_THING,
            events,
            context
        );
    }
};
```

`HttpChannel` has no `deleteThing` method yet. Add one in `channels/http-channel.ts` that calls `deleteThing` from
`http-util.ts`.

### 3. Add operation constant and channel support (`common.ts`)

```typescript
// Add operation name for metrics
export const OPERATION_DELETE_THING = 'deleteThing';

// Add supported channels
export const SCENARIO_SUPPORTED_CHANNELS: Record<ScenarioName, ChannelName[]> = {
    ...
    [DELETE_THING]: [CHANNEL_HTTP],  // Add supported channels
};
```

### 4. Register in processor (`processor.ts`)

```typescript
// Import
import { deleteThingScenario } from './scenarios/delete-thing-scenario';

// Add wrapper function
export async function runDeleteThing(context: any, events: any): Promise<void> {
    await runScenario(context, events, deleteThingScenario);
}
```

### 5. Map to Artillery config (`artillery.ts`)

```typescript
const SCENARIO_FUNCTION_NAMES: Record<ScenarioName, string> = {
    ...
    [DELETE_THING]: 'runDeleteThing',
};
```

### 6. Configure in `config.yml`

```yaml
scenarios:
  - name: deleteThing
    enabled: true
    channels:
      - name: http
        weight: 1
```

### 7. Add to the report (`parse-results.js`)

Add the operation name to `OPERATIONS` and the scenario name to `SCENARIOS`.

## Troubleshooting

### Connection Timeout Errors
Increase `connections.openMaxRetries` in `config.yml` (or set `CONNECTION_OPEN_MAX_RETRIES`), or check that Ditto and Kafka are accessible.

### Turn debug log level
Set `DEBUG_LOGGING=1`

### Kafka Consumer Timeout
Increase `connections.kafka.topics.createUpdateThing.maxWaitDuration` in `config.yml` (or set
`CREATE_UPDATE_THING_CONSUMER_MAX_WAIT_DURATION`).

## Examples

### Full Test with Thing Creation, configure the correct endpoints for ditto in config.yml and run
```bash
npm run test
```

## Kubernetes Deployment

### Prerequisites

- Kubernetes cluster that can access the image you build (no public image is available)
- Default StorageClass with dynamic provisioning, or a matching PersistentVolume (for the PVC that stores the test results)

### Build the image

Run from the repository root:

```bash
docker build -t artillery-test:0.0.1 -f artillery-test/Dockerfile .
```

Make the image available to your cluster, for example by pushing it to a registry the cluster can access. If its name
or tag changes, update `image` in [kubernetes/artillery-test.yaml](kubernetes/artillery-test.yaml).

### Deployment

Before deploying, replace the `localhost` addresses in `config.yml` (and in `test.env`, if you use it) with addresses
that can be reached from the cluster. The image does not contain `config.yml`, and all scenarios are disabled in the
built-in defaults, so the `artillery-test-config` ConfigMap is needed to run any scenarios.

If you use both `test.env` and the secret, remove the credentials from `test.env` first. Otherwise, they override the
values in the secret. Also check the other values, because `test.env` overrides `config.yml`.

Run from the repository root:

```bash
kubectl create namespace mmock
kubectl create configmap -n mmock mmock-config --from-file mmock/
kubectl create -f kubernetes/mmock.yaml

cd artillery-test/

# Create config
kubectl create configmap artillery-test-config --from-file=config.yml

# Create environment overrides (optional)
kubectl create configmap artillery-test-env --from-env-file=test.env

# Create secrets for sensitive data (optional)
kubectl create secret generic artillery-test-secrets \
  --from-literal=DITTO_DEVOPS_USER=devops \
  --from-literal=DITTO_DEVOPS_PASSWORD=secret

# Deploy the job
kubectl create -f ../kubernetes/artillery-test.yaml

# Watch the test progress
kubectl logs -f job/artillery-test

# Check job status
kubectl get job artillery-test
```

### Access Test Results

Run from the `artillery-test/` directory:

```bash
kubectl create -f ../kubernetes/artillery-results.yaml
kubectl cp artillery-results:/results/results.json ./results.json
kubectl delete pod artillery-results

# Generate report from results
npm run report
```

### Cleanup

```bash
kubectl delete job artillery-test
kubectl delete configmap artillery-test-config artillery-test-env --ignore-not-found
kubectl delete secret artillery-test-secrets --ignore-not-found
kubectl delete pvc artillery-test-results
```

### Customizing the Kubernetes Job

Edit [kubernetes/artillery-test.yaml](kubernetes/artillery-test.yaml) to:

- Adjust resources: Modify CPU/memory requests and limits
- Add node selectors or tolerations for specific node placement
- Change the config path via `CONFIG_PATH` environment variable

## Further Reading

- [Artillery Documentation](https://www.artillery.io/docs)
- [Eclipse Ditto Documentation](https://eclipse.dev/ditto/)
- [Ditto JavaScript Client](https://github.com/eclipse-ditto/ditto-clients/tree/master/javascript)
- [KafkaJS Documentation](https://kafka.js.org/)

## Contributing, Security and License

- Contributions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). This project follows the Eclipse Foundation [Community Code of Conduct](CODE_OF_CONDUCT.md).
- Please report vulnerabilities through coordinated disclosure, as described in [SECURITY.md](SECURITY.md), not through public issues.
- The Eclipse Ditto Benchmark Tool is part of the [Eclipse Ditto](https://eclipse.dev/ditto) project and is licensed under the [Eclipse Public License 2.0](LICENSE). See [NOTICE.md](NOTICE.md) for copyright, trademark and third-party information.
