For a detailed instructions on installing pyenv on macOS, see the [pyenv README](https://github.com/pyenv/pyenv#how-it-works).

Install pyenv with Homebrew:

```
brew update
brew install pyenv
```

The current version of pyenv on homebrew (2.2.5 s of April 2022) does not have a definition for "nogil" Python, so you will need to download it:

```
curl "https://raw.githubusercontent.com/pyenv/pyenv/master/plugins/python-build/share/python-build/nogil-3.9.10" -o nogil-3.9.10
```

Now you can install the downloaded definition:

```
pyenv install nogil-3.9.10
```

Now that "nogil" Python is installed, you can delete the downloaded definition file:

```bash
rm nogil-3.9.10
```

To use the "nogil" version as your default version run:

```bash
pyenv global nogil-3.9.10
```

Now you can just run "python":

```
$ python
Python 3.9.10 (main, Apr 29 2022, 13:11:21)
[nogil, GCC 9.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
```