Welcome to the pg_hint_plan wiki!

# How to create rpms

* create environments for rpmbuild 
* start postgresql server of target version
* `make`
* `make installcheck`
* `make rpm14`   # you can see the rpm files in `($TOP)/RPMS/x86_64`