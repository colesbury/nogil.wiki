## Building the Docker images

These are notes on how to build the Docker images.

```
today=$(date +%Y-%m-%d)
commit=$(git rev-parse HEAD)
```

Build Python image

```
docker build -t "colesbury/python-nogil" --build-arg commit=$commit docker/
docker tag "colesbury/python-nogil" "colesbury/python-nogil:$today"
docker push colesbury/python-nogil
```

Build Python+CUDA image

```
docker build -t "colesbury/python-nogil-cuda" --build-arg commit=$commit docker/cuda/
docker tag "colesbury/python-nogil-cuda" "colesbury/python-nogil-cuda:$today"
docker push colesbury/python-nogil-cuda
```