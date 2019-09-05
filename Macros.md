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

## Frequently used macros:

| Macro | Definition | Comment |
| :--   | :--        | :--     |
| `%setup -q` | `rm -rf <package>-<version>` (simplified) | Remove the existing directory |
| `%{_prefix}` | `/usr` |  |
| `%{_localstatedir}` | `/var` |  |
| `%{_sysconfdir}` | `/etc` |  |
| `%{_datarootdir}` | `/usr/share` |  |
| `%{_datadir}` | `%{_datarootdir}` |  |
| `%{_bindir}` | `/usr/bin` |  |
| `%{__make}` | `/usr/bin/make` |  |
| `%{__install}` | `/usr/bin/install` |  |
| `%{buildroot}` | `~/rpmbuild/BUILDROOT/%{name}-%{version}-%{release}.x86_64` | x86_64 can change on a different architecture |

Learn more at [Fedora Packaging Guidelines](https://docs.fedoraproject.org/en-US/packaging-guidelines/RPMMacros/)

## Defining Your Own Macros

You can define your own macros, use:

```yaml
%global <name>[(opts)] <body>
```

Older RPM SPEC files may use the following macro pattern:

```yaml
%define <name> <body>
```

The differences between `%define` and `%global` macros are as follows:

- `%define` has local scope, which means that it applies only to a specified part of a SPEC file. In addition, the body of a %define macro is expanded when used—​it is lazily evaluated.
- `%global` has global scope, which means that it applies to an entire SPEC file. In addition, the body of a %global macro is expanded at definition time.

Examples:

```yaml
%global githash abc1234
%define haproxy_user haproxy
```

**Macros are always evaluated, even in comments**.
To comment out macro, use `%%`. For example: `%%global`
