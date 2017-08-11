## Preparation
### Ubuntu 16
```
# for virtualenv
sudo aptitude install build-essential python-dev libenchant-dev python-virtualenv
# for docs
sudo aptitude install libffi-dev libssl-dev
```

### CentOS 7
```
sudo yum install libffi-devel openssl-devel
```

### Let's party
```
git clone https://github.com/buildbot/buildbot
cd buildbot
make virtualenv
. .venv/bin/activate
make docs
```