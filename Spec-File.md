# RPM spec file

We will use HAProxy as an example for this RPM packaging guide

Create a spec file with `vim rpmbuild/SPECS/haproxy.spec`

Vim will create a skeleton for the spec file

```yaml
Name:
Version:
Release:    1%{?dist}
Summary:
Group:
License:
URL:
Source0:
BuildRequires:
Requires:

%description

%prep

%setup -q

%build

%configure
make %{?_smp_mflags}

%install
make install DESTDIR=%{buildroot}

%files

%doc

%changelog

```

Read [Macros](./Macros) chapter for explaination about `1%{?dist}`, `%{?_smp_mflags}`, `%{buildroot}`

Read Items chapters for explaination about `%prep`, `setup`, `%configure`...
