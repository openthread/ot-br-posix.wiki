Welcome to the OpenThread Border Router wiki!

# Overview

OpenThread Border Router is an implementation of **Border Router** role of Thread networking protocol, which provides connectivity of devices in Thread Network to other devices in external networks.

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
# mDNS dependencies
sudo apt-get install -y libavahi-common-dev libavahi-core-dev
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
sudo systemctl start wpantund br-ba br-web-mdns
```

## Start at boot

```sh
sudo systemctl enable wpantund br-ba br-web-mdns
```
