# Requirements

Scout Suite is written in Python and supports the following versions:

-   3.5
-   3.6
-   3.7

The required libraries can be found in the
[requirements.txt](https://github.com/nccgroup/ScoutSuite/blob/master/requirements.txt) file.

We recommend using a virtual environment.

# Installation via PIP

```sh
$ virtualenv -p python3 venv
$ source venv/bin/activate
$ pip install scoutsuite
$ scout --help
```

# Installation from Git

```sh
$ git clone https://github.com/nccgroup/ScoutSuite
$ cd ScoutSuite
$ virtualenv -p python3 venv
$ source venv/bin/activate
$ pip install -r requirements.txt
$ python scout.py --help
```
