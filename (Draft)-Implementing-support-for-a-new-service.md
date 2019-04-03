# Table of contents
* [Introduction](#introduction)
* [AWS](#aws)
* [Azure](#azure)
* [GCP](#gcp)

# Introduction
This guide describes the process of implementing support for a new service for Amazon Web Services (AWS), Azure and Google Cloud Platform (GCP).

# AWS

For this example, we will implement the AWS Lambda service. 

## Setup 
* Create a `awslambda` folder under `providers\aws\services\`
* Create a `service.py` file under `providers\aws\services\awslambda\`

## Implementing the service

Implementing an AWS service is pretty straightforward.  A simple service (like AWS lambdas) usually consists of two classes: a child of `Regions`, and a child of `AWSResource`. Of course, it can get way more complex if the service contains multiple nested resources.

The `AWSResource` child class usually consists of two methods: an implementation of the `fetch_all` method, which does three things:
1. Fetch the resources through the facade
2. Parse the raw resources
3. Populate its internal dictionary with the parsed resources

```py
class RegionalLambdas(AWSResources):
    async def fetch_all(self, **kwargs):
        # (1) Fetching
        raw_functions  = self.facade.awslambda.get_functions(self.scope['region'])
        
        for raw_function in raw_functions:
            # (2) Parsing
            name, resource = self._parse_function(raw_function)
            
            # (3) Populating
            self[name] = resource

    def _parse_function(self, raw_function):
        raw_function['name'] = raw_function.pop('FunctionName')
        return (raw_function['name'], raw_function)
```

The `Regions` implementation is also pretty straightforward. 
1. Define the `_children` attribute. The tuples should have the following format: (<child_resource_class>, <child_name>)
2. Call the super constructor provide the service name
3. You may want to override the fetch_all method if you need to do some processing, just make sure you call the super `fetch_all`

```py
class Lambdas(Regions):
    # (1) define the children
    _children = [
        (RegionalLambdas, 'functions')
    ]
    
    def __init__(self):
        # (2) call the `super` init and provide the service call
        super(Lambdas, self).__init__('lambda')
```

You might also need to implement methods in the facade to fetch your data.

# Azure (TODO)

To be written by [@misg](https://github.com/misg).

# GCP (TODO)

To be written by [@misg](https://github.com/remi05).
