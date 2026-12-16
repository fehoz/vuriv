# vuriv examples

Worked examples for vuriv: each one shows a small input with a fk check problem and the exact report it produces.

## Example 1

```
$ vuriv sample1.txt
vuriv: statement 1: warn (fk check)
```

Exit status: 1.

## Example 2

```
$ vuriv sample2.txt
vuriv: statement 2: ok (fk check)
```

Exit status: 0.

## Example 3

```
$ vuriv sample3.txt
vuriv: statement 3: fix (fk check)
```

Exit status: 1.

