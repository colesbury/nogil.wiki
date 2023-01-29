## Prerequisites

You will need `curl`, `git`, and a number of other packages installed first. See [pyenv's suggested build environemnt](https://github.com/pyenv/pyenv/wiki#suggested-build-environment) for instructions on how to install prerequisite packages for your Linux distribution.

## Installation

Install [pyenv](https://github.com/pyenv/pyenv) and restart the current shell:

```bash
curl https://pyenv.run | bash
exec $SHELL
```

If you have an existing pyenv environment, run "update" to grab the latest definition files:

```bash
pyenv update
```

Now you can install the "nogil" version of Python:

```bash
pyenv install nogil-3.9.10-1
```

To use the "nogil" version as your default version run:

```bash
pyenv global nogil-3.9.10-1
```

Now you can just run "python":

```
$ python
Python 3.9.10 (main, Apr 29 2022, 13:11:21)
[nogil, GCC 9.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```
