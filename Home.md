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

# Get started

We follow philosophy of [Scripts to Rule Them All](https://github.com/github/scripts-to-rule-them-all). Validated platforms include:

* Raspberry Pi 3B (running recent [Raspbian Jessie Lite](https://www.raspberrypi.org/downloads/raspbian/))

## Prepare OpenThread

For example, build OpenThread for CC2538

```sh
git clone https://github.com/openthread/openthread.git
cd openthread
# Enable required features
make -f examples/Makefile-cc2538 TMF_PROXY=1 BORDER_ROUTER=1 DISABLE_DOC=1 JOINER=1
```
Then follow the [Guide](https://github.com/openthread/openthread/blob/master/examples/platforms/cc2538/README.md) to get and flash firmware.

## Build and Install

```sh
# Install dependencies
./script/bootstrap

# Build and install border router and wpantund
./script/setup
```

## Configure

Edit `/etc/wpantund.conf` according to the comments. Basically only path to NCP's serial port is required. Plug in the NCP mode OpenThread
device and check the corresponding device file of it. Here's an example when the device's serial port is `/dev/ttyUSB0`.

```
Config:NCP:SocketPath "/dev/ttyUSB0"
```

## Start services

All border router services will be automatically started on next boot. Or you can start immediately by:

```sh
./script/server
```