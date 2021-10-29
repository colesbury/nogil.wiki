```
CFLAGS="-fsanitize=thread" LDFLAGS="-fsanitize=thread -pthread" ./configure --with-pydebug
make clean
make -j
```

```
TSAN_OPTIONS="suppressions=./suppressions.txt" ./python
```
