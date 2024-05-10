# Digital Ocean

# Introduction

Scout Suite was designed to work seamlessly on machines used to make DigitalOcean API calls through `doctl` CLI or [pydo](https://github.com/digitalocean/pydo) library.

In the following section, we will discuss in further details various configurations for DigitalOcean.

## Simple usage

Using a computer already configured to use the `doctl` CLI or PyDO, you may use Scout using the following command:
```bash
$ python scout.py do
```

# CLI Parameters

You can launch an Scout Suite as so:
```bash
$ python scout.py do --token <TOKEN> 
```

If your environment has Spaces Object, then you may need an access key and its secret:
```bash
$ python scout.py do --token <TOKEN> --access_key <ACCESS KEY> --access_secret <SECRET KEY>
```

