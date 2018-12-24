## Write changes in fragments file.

```sh
$ echo "Added new feature" > news/123.feature
```

## Check draft

```sh
$ poetry run towncrier --draft
```

## Generate CHANGELOG.rst

```sh
$ poetry run towncrier
```