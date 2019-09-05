# Macros

Perform text substitutions

If you see an unfamiliar macro, you can evaluate it with:

```sh
$ rpm --eval %{_MACRO}
```

For example:

```sh
$ rpm --eval %{_prefix}
/usr
$ rpm --eval %{?dist}
.el7
```

Frequently used macros:

| Macro | Definition | Comment |