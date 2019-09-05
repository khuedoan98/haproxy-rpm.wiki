# Start building

`build.sh`

```sh
#!/bin/sh

# Install package's build dependencies
yum install pcre2-devel zlib-devel openssl-devel systemd-devel

# Create the actual RPM package
rpmbuild -bb haproxy.spec
```
