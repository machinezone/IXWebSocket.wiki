To test your change please run the unittest locally first, by running `make test`.

To run the travis gcc+tsan locally:

```
ln -sf docker/Dockerfile.ubuntu_xenial Dockerfile
make docker
```