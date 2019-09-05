# Creates working directories

```sh
rpmdev-setuptree
```

This command will create an `rpmbuild` folder in your `$HOME`. You can change this directory location in `~/.rpmmacros`

```
rpmbuild/
├── BUILD
├── RPMS
├── SOURCES
├── SPECS
└── SRPMS
```

- `BUILD`: various `%buildroot` directories are created here, useful for investigating failed build
- `RPMS`: contain binary RPM packages
- `SOURCES`: put source code archive and patches here
- `SPECS`: put your spec files here
- `SRPMS`: contain source RPM packages
