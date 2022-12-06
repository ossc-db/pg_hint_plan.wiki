Welcome to the pg_hint_plan wiki!

# How to create rpms

* create environments for rpmbuild

```
$ su - postgres
$ rpmdev-setuptree
```

* start postgresql server of target version
* `make`
* `sudo make install`
* `make installcheck`
* `make rpms`   # You can see the rpm files in `($TOP)/RPMS/x86_64`