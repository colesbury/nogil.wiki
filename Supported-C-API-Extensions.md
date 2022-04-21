The table below lists C API extensions with pre-built pip wheels that are compatible with "nogil" Python, as well as a few popular extensions that do not currently work with nogil Python.

Note that even the "supported" extensions are not well tested. Please file GitHub issue if you run into any problems.

Some extensions require changes to correctly work with nogil Python. The link to these changes are in the "fork" column.

| Extension     | Status        | Versions           | Fork   |
| ------------- | ------------- | ------------------ | ------ |
| cffi          | OK            |                    | [cffi](https://github.com/colesbury/cffi/tree/v1.14.6-nogil)     |
| cryptography  | OK.           | 36.0.2             | [cryptography](https://github.com/colesbury/cryptography/tree/36.0.2-nogil)       |
| cymem         | OK            |                    |        |
| cython        | OK            | 0.29.26            | [cython](https://github.com/colesbury/cython/tree/0.29.26-nogil) |
| h5py          | OK            |                    |        |
| jax           | OK            | 0.1.75             | [jax](https://github.com/colesbury/jax/tree/jaxlib-v0.1.75-nogil) |
| kiwisolver    | OK            |                    |        |
| llvmlite      | OK            | 0.37.0             |        |
| lxml          | OK            |                    |        |
| markupsafe    | OK            |                    |        |
| matplotlib    | OK            |                    |        |
| numba         | Not working   |                    |        |
| numpy         | OK            | 1.19.3,1.19.4      | [numpy](https://github.com/colesbury/cython/tree/1.19.4-nogil)   |
| opencv-python | OK            |                    |        |
| orjson        | OK            |                    |        |
| pglast        | OK            |                    | [pglast](https://github.com/colesbury/pglast/tree/v3.8-nogil)    |
| pillow        | OK            | 8.4.0              |        |
| protobuf      | TODO          |                    |        |
| psycopg2-binary | OK          |                    |        |
| pyarrow       | Not working   |                    |        |
| pybind11      | OK            | 2.6.2              | [pybind11](https://github.com/colesbury/pybind11/tree/v2.6.2-nogil)  |
| pydantic      | OK            | 1.8.2              |        |
| pytorch       | OK            | 1.9.0 (CUDA 11.0)  |        |
| scikit-learn  | OK            | 1.0.2              |        |
| scipy         | OK            |                    | [scipy](https://github.com/colesbury/scipy/tree/v1.7.1-nogil)    |
| spacy         | OK            |                    |        |
| thinc         | OK            |                    |        |
| torchvision   | OK            | 0.10.0             |        |

## Notes

### Jax
Seems to work, but I'm not sure about using Jax from multiple threads. Need someone with Jax expertise.

### Numba
The [interpreter.py](https://github.com/numba/numba/blob/master/numba/core/interpreter.py) file needs to be updated for the nogil interpreter's bytecode.

### PyArrow
I haven't figured out how to build it from source yet.

### PyTorch
Believed to work well.
