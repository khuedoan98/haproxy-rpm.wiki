# Body items

Example:

| Directive | Definition |
| :-------- | :--------- |
| %description | Full description of the software |
| %prep | Command(s) to prepare the software to be built, for example, unpacking the archive in Source0. This directive can contain a shell script |
| %build | Command(s) for actually building the software into machine code or byte code |
| %install | Command(s) for copying the desired build artifacts from the %builddir (where the build happens) to the %buildroot directory (which contains the directory structure with the files to be packaged). This usually means copying files from ~/rpmbuild/BUILD to ~/rpmbuild/BUILDROOT and creating the necessary directories in ~/rpmbuild/BUILDROOT |
| %pre | Command(s) to run before installation |
| %post | Command(s) to run after installation |
| %preun | Command(s) to run before uninstallation |
| %postun | Command(s) to run after uninstallation |
| %check | Command(s) to test the software |
| %files | List of files that will be installed in the end user’s system. |
| %changelog | Changelog between different Version or Release builds. |

```yaml
%description
HAProxy is a TCP/HTTP reverse proxy which is particularly suited for high
availability environments. Indeed, it can:
 - route HTTP requests depending on statically assigned cookies
 - spread load among several servers while assuring server persistence
   through the use of HTTP cookies
 - ...

%prep
%setup -q

%build

%{__make} %{?_smp_mflags} CPU="generic" TARGET="linux-glibc" USE_CRYPT_H=1 USE_SYSTEMD=1 USE_LINUX_TPROXY=1 USE_GETADDRINFO=1

%install
%{__make} install-bin DESTDIR=%{buildroot} PREFIX=%{_prefix} TARGET="linux2628"

%pre
getent group %{haproxy_group} >/dev/null || \
    groupadd -r %{haproxy_group}
getent passwd %{haproxy_user} >/dev/null || \
    useradd -r -g %{haproxy_user} -d %{haproxy_homedir} \
    -s /sbin/nologin -c "haproxy" %{haproxy_user}
exit 0

%post
%systemd_post %{name}.service

%preun
%systemd_preun %{name}.service

%postun
%systemd_postun_with_restart %{name}.service

%files
%config(noreplace) %{haproxy_confdir}/%{name}.cfg

%changelog
* Tue Aug 20 2019 Khue Doan <khued@vng.com.vn> - 1.8.21-1
- Initial packaging
```
