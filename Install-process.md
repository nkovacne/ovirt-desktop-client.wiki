On Debian/Ubuntu environments, make sure to install these packages:
```
python python-dev python-virtualenv qt5-default libcurl4-openssl-dev libxml2 libxml2-dev libxslt1-dev libssl-dev virt-viewer
```

On RHEL environments, make sure to install these packages:
```
python python-devel python-virtualenv python-pip gcc gcc-c++ qt5-qtbase qt5-qtbase-devel libcurl-devel libxml2 libxml2-devel libxslt-devel openssl-devel virt-viewer
```

There are 2 sets of instructions you might follow: The short or the long way. You'll need to install 2 components which are SIP and PyQt5 and evidences show that the process to install them is very platform-dependent, so under Ubuntu you'll need to do some steps that might differ quite much from a CentOS platform, for example. The long way aims to be platform independent and should work for most systems. Otherwise, please open an issue.

#### Short way

The short way of installing required components is that you find out which packages correspond to both SIP and PyQt5 and install them. Either via `yum` if you're using RHEL-based systems or `apt-get` under Debian-based, and so on.

Optionally, you can install a `virtualenv` (using the `python-virtualenv` package). This is more a preference matter, some people prefer installing everything under a virtualenv, other prefer the system-wide way.

#### Long (but reliable) way

1. Create the project directory and create a *virtualenv* inside:
   ```
   mkdir ovirt-desktop-client
   cd ovirt-desktop-client
   virtualenv --always-copy venv
   . venv/bin/activate
   ```

2. You have to download the SIP and PyQT5 projects and install them manually. Starting with SIP, [download](https://sourceforge.net/projects/pyqt/files/sip/) the *tar.gz* file to your ~/ovirt_client directory, uncompress it and compile it.
   ```
   tar zxvf sip-X.X.X.tar.gz
   cd sip-X.X.X
   python configure.py
   make
   make install
   cd ..
   ```

3. Let's do the same with [PyQT5](https://www.riverbankcomputing.com/software/pyqt/download5).
   ```
   tar zxvf PyQt-gpl-X.X.tar.gz
   cd PyQt-gpl-X.X
   python configure.py
   make
   make install
   cd ..
   ```

4. Clone the oVirt-desktop-client project:
   ```
   git clone https://github.com/nkovacne/ovirt-desktop-client.git
   ```

5. Install the Python requisites with `pip`:
   ```
   pip install -r ovirt-desktop-client/requisites.txt
   ```

6. You're done. Even if you have not configured settings yet, you can try to start the application just to see if it works.
   ```
   python ovirt-desktop-client/ovirtclient.py
   ```
### Installation troubleshooting

Some environments seem to have their own peculiarities and installing SIP or PyQT5 might not go as smoothly as described above. Here are some known potholes.

#### SIP: Permission denied on make install

This happens when you're working inside a *virtualenv*, probably with an unprivileged user and *make install* will still try to copy files inside `/usr/local/...` instead of your virtualenv. You'll see something like this:

```
make[1]: entering directory « /stck2/stck2.2/ptoniato/python/pip/virtualenv-1.10.1/provaenv/build/SIP/sipgen »
cp -f sip /stck2/stck2.2/ptoniato/python/pip/virtualenv-1.10.1/provaenv/bin/sip
make[1]: leaving directory « /stck2/stck2.2/ptoniato/python/pip/virtualenv-1.10.1/provaenv/build/SIP/sipgen »
make[1]: entering « /stck2/stck2.2/ptoniato/python/pip/virtualenv-1.10.1/provaenv/build/SIP/siplib »
cp -f sip.so /stck2/stck2.2/ptoniato/python/pip/virtualenv-1.10.1/provaenv/lib/python2.7/site-packages/sip.so
strip /stck2/stck2.2/ptoniato/python/pip/virtualenv-1.10.1/provaenv/lib/python2.7/site-packages/sip.so
cp -f /stck2/stck2.2/ptoniato/python/pip/virtualenv-1.10.1/provaenv/build/SIP/siplib/sip.h /usr/local/python/include/python2.7/sip.h
cp: cannot create regular file « /usr/local/python/include/python2.7/sip.h »: Permission denied
make[1]:  [install] Error 1
make[1]: leaving directory « /stck2/stck2.2/ptoniato/python/pip/virtualenv-1.10.1/provaenv/build/SIP/siplib »
make:  [install] Error 2
```

To solve it, run `python configure.py` specifying the include dir (i.e., your virtualenv's include dir where files should actually be installed).

   ```
   python configure.py --incdir=../venv/include/python2.7
   ```

Then, run `make` and `make install` again.

#### PyQT5: Error: Make sure you have a working sip on your PATH or use the --sip argument to explicitly specify a working sip.

This error shows up when the `configure.py` file is unable to find a valid SIP include directory. To solve it, simply force it specifying the `--sip-incdir` option:

   ```
   python configure.py --sip-incdir ../sip-X.X.X/siplib
   ```