# Preamble items

| Directive | Definition |
| :-------- | :--------- |
| Name | Base name of the package |
| Group | The [Packaging group](https://fedoraproject.org/wiki/RPMGroups) this package belongs to |
| Version | Upstream version number |
| Release | Number of times this version of the software was released. Normally, set the initial value to 1%{?dist} (release and distro, see [Macros](./Macros) section for more information), and increment it with each new release of the package |
| Summary | Brief. one line summary of the package |
| Liscense | License of the software being packaged |
| URL | Upstream project website |
| SourceN | Path or URL to the compressed archive or file of the upstream source code |
| PatchN | Patch to apply to the source code if necessary |
| BuildRequires | List of packages required for building the program |

Example:

```yaml
Name:           haproxy
Version:        1.8.21
Release:        1%{?dist}
Summary:        The Reliable, High Performance TCP/HTTP Load Balancer
License:        GPLv2+
URL:            http://www.haproxy.org/
Source0:        http://www.haproxy.org/download/1.8/src/haproxy-%{version}.tar.gz
Source1:        %{name}.service
Source2:        %{name}.cfg
Source3:        %{name}.logrotate
Source4:        %{name}.sysconfig
Source5:        halog.1
BuildRequires:  gcc systemd-devel systemd
```
