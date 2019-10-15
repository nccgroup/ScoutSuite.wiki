## Install

1. Clone the repository, and `cd` to the directory
1. `docker build -t scoutsuite:latest .`

## Run

```sh
docker run --rm -t \
-v /home/<user>/.aws:/root/.aws:ro \
-v "$(pwd)/results:/opt/scoutsuite-report" \
scoutsuite:latest \
aws
```