# repup-cname-stats examples

Worked examples for repup-cname-stats: each one shows a small input with a cname stats problem and the exact report it produces.

## Example 1

```
$ repup-cname-stats sample1.txt
repup-cname-stats: record 1: warn (cname stats)
```

Exit status: 1.

## Example 2

```
$ repup-cname-stats sample2.txt
repup-cname-stats: record 2: ok (cname stats)
```

Exit status: 0.

## Example 3

```
$ repup-cname-stats sample3.txt
repup-cname-stats: record 3: warn (cname stats)
```

Exit status: 1.

