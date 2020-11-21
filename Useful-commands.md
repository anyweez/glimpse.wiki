## Generate maps

```
python3 gen.py [num_maps]
```

## Profile and view performance

```
python3 -m cProfile -o results.prof gen.py [num_maps]
python3 -m snakeviz results.prof
```