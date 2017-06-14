## on Linux

```
virtualenv --no-site-packages sandbox
source sandbox/bin/activate
pip install --upgrade pip
git clone git://github.com/buildbot/buildbot.git src
cd src
pip install -e master
pip install -e worker
# for building docs
pip install buildbot[docs]

make docs
```