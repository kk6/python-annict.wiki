## Sync README.md / README.rst

The original is `README.md`. Please generate `README.rst` based on this.

```sh
$ pandoc -f markdown -t rst -o README.rst README.md
```

## Generate docs

```sh
$ cd docs/
$ poetry run make html
```