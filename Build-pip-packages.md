```
git clone https://github.com/colesbury/nogil-install.git
cd nogil-install/pip
```

Build first sets of packages:

```
./cython.sh
./cffi.sh
./pybind11.sh
```

Build NumPy (requires cython):

```
./numpy.sh
```

Build more pacakges:

```
./blis.sh
./cffi.sh
./cymem.sh
./h5py.sh
./jax.sh
./llvmlite.sh
./lxml.sh
./markupsafe.sh
./opencv-python-headless.sh
./opencv-python.sh
./orjson.sh
./pglast.sh
./pillow.sh
./protobuf.sh
./psycopg2-binary.sh
./pydantic.sh
./scipy.sh
./thinc.sh
```

Build matplotlib (requires Pillow and NumPy)

```
./matplotlib.sh
```

Build spacy (depends on thinc, markuplib, and blis)

```
./spacy.sh
```

## Build PyTorch

First build the `nogil/pytorch` Docker image which combines the `nogil/manylinux2014_x86_64` with the `pytorch/manylinux-cuda110` image. Then run the `pytorch.sh` and `torchvision.sh` scripts.

```
cd nogil-install/pip/pytorch
docker build -t "nogil/pytorch" .
./pytorch.sh
./torchvision.sh
```

