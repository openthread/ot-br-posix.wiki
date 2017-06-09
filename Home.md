Welcome to the OpenThread Border Router wiki!

# Overview

OpenThread Border Router is an implementation of **Border Router** role of Thread networking protocol, which provides connectivity of devices in Thread Network to other devices in external networks.

<img src="https://gist.githubusercontent.com/beriberikix/f0b0650193846692db75ba3e75a9a11c/raw/4d4e4a721b1c329381efef8259fc3a3185068249/borderrouter_webui.png" alt="Management Web UI" width="640px">

_Border Router Management UI_

# Features

* Web GUI to manage Thread network
* Border agent of *Mesh Commissioning Protocol*

# Components

* mDNS Publisher
* Border Agent
* Web Service

# Installation

## Dependencies

```sh
# build tools
sudo apt-get install -y build-essential ctags doxygen autoconf-archive libtool autoconf cmake
curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo npm -g install bower
# mDNS dependencies
sudo apt-get install -y libavahi-common-dev libavahi-client-dev avahi-daemon
# border-agent dependencies
sudo apt-get install -y dbus libdbus-1-dev
```

## Build

```sh
./bootstrap
./configure --prefix=/usr --sysconfdir=/etc
make
sudo make install
```

## Run

```sh
sudo systemctl start wpantund otbr-agent otbr-web
```

## Start at boot

```sh
sudo systemctl enable wpantund otbr-agent otbr-web
```
