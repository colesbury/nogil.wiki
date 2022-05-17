For a detailed instructions on installing pyenv on macOS, see the [pyenv README](https://github.com/pyenv/pyenv#how-it-works).

Install pyenv with Homebrew. You need pyenv v2.3.0 or later:

```
brew update
brew install pyenv
```

Now you can nogil Python:

```
pyenv install nogil-3.9.10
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