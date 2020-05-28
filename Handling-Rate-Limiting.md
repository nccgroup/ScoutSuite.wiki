This page details two options to handle rate limiting. This is especially common for large AWS accounts.

# Default Behavior

Scout handles rate limiting by implementing an incremental backoff. When the tool detects that the cloud provider is throttling requests, instead of attempting to make a second API call immediately, it will do so with incremental delays.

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

It should be noted that all of the above work the same for all services, due to the architecture.