# wiraq examples

Worked examples for wiraq: each one shows a small input with a encode lint problem and the exact report it produces.

## Example 1

```
$ wiraq sample1.txt
wiraq: URL 1: ok (encode lint)
```

Exit status: 0.

## Example 2

```
$ wiraq sample2.txt
wiraq: URL 2: warn (encode lint)
```

Exit status: 1.

## Example 3

```
$ wiraq sample3.txt
wiraq: URL 3: fix (encode lint)
```

Exit status: 1.

