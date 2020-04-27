The below provides some guidance towards how to run Scout Suite in a container.

1. Clone the repository, and `cd` to the directory
1. Build the Docker image: `docker build -t scoutsuite:latest .`
1. Start the container:
```sh
docker run --rm -t \
-v ~/.aws:/root/.aws:ro \
-v "$(pwd)/results:/opt/scoutsuite-report" \
scoutsuite:latest \
aws
```

The resulting report will be written to the `$(pwd)/results` folder.