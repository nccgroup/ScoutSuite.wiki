# Table of contents
* [Introduction](#introduction)
* [Dependencies](#dependencies)
* [Structure](#structure)
* [Authentication strategy](#authentication-strategy)
* [Provider](#provider)
* [Services](#services)
* [Metadata](#metadata)

# Introduction
This guide describes the process of implementing support for a new provider. We worked really hard to streamline the process of implementing a provider. The thing is, Scout Suite is a big software. We decided it was better to keep some things explicit than abstracting too much. This means you're going to have to write a bit of code.

To demonstrate how one would go about implementing a new provider, we will implement a fictional provider called _Neat Services For the Web_ (NSFW).

# Dependencies
You are probably going to need to use some kind of library in order to communicate with the cloud provider you are integrating to Scout. That's fine, add the required dependencies to `requirements.txt`.

# Structure
Scout's codebase is separated into different providers. You will find most of the files related to _AWS_ under the `ScoutSuite/providers/aws` folder, for example. You can go ahead and create a folder for your new provider. In our case, we will create the `ScoutSuite/providers/nsfw` folder.

There are 4 important files you are going to need.
1. `autentication_strategy.py`
2. `provider.py`
3. `services.py`
4. `metadata.json`

In the following sections, we will dive deep into each of these files.

# Authentication strategy
The authentication strategy is a class that must, given some arguments, return credentials necessary to authenticate to the API client. It is used in the `run_scan` method.

This is what `authentication_strategy.py` should look like:
```py
class NSFWAuthenticationStrategy(AuthenticationStrategy):

    def authenticate(self, **kwargs):
        # You should get the credentials here and return them.
        return credentials
```

You also need to register your new authentication strategy in the `_strategies` dictionary found in the `providers\base\authentication_strategy_factory.py` file. Otherwise, you will get an `InvalidAuthenticationStrategyException`.


# Provider

TODO

# Services

The services file is where you register all your services, hence the name. For our provider, it will look something like this:

```py
class NSFWServicesConfig(BaseServicesConfig):

    def __init__(self, credentials: NSFWCredentials= None, **kwargs):
        super(NSFWServicesConfig, self).__init__(credentials)

        # This is where you would instantiate your provider's client library facade. You can then inject it into your services.
        facade = NSFWFacade(credentials)

        # Here, you register your services. The three following services are fictional.
        self.sqldatabase = Databases(facade)
        self.network = Networks(facade)
        self.virtualmachines = VirtualMachines(facade)

    # This is used by the base class
    def _is_provider(self, provider_name):
        return provider_name == 'nsfw'

```

# Metadata

# Provider implementation checklist