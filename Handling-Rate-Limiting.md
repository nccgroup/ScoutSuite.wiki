This page details two options to handle rate limiting. This is especially common for large AWS accounts.

# Default Behavior

Some cloud providers implement rate limiting. this is especially true for aws, who have a poor implementation (https://docs.aws.amazon.com/AWSEC2/latest/APIReference/throttling.html). this affects all tools.

Scout handles rate limiting by implementing an incremental backoff. When the tool detects that the cloud provider is throttling requests, instead of attempting to make a second API call immediately, it will do so with incremental delays. In addition, a number of optional configurations can help ensure Scout does not reach these limits.

# Options

The following options are available to limit 

Limiting the workers (threads):

```console
  --max-workers MAX_WORKERS
                        Maximum number of threads (workers) used by Scout
                        Suite (default is 10)
```

Limiting the requests per second:

```console
  --max-rate MAX_RATE   Maximum number of API requests per second
```

Look at the doc to figure out adequate values https://docs.aws.amazon.com/AWSEC2/latest/APIReference/throttling.html.

## Caveat

It should be noted that all of the above work the same for all services, due to the architecture.