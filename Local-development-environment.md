# Local development environment guide

This guide explains the basics of setting up a Jekyll development environment (installing Ruby, Node.js and related helpful tools), so that you can run and modify a Jekyll-based project on your own computer.

## Before Starting
There are a couple of pre-requisites that must be installed on your system before you can continue.

### OS X Environments
For more recent versions of OS X, the Xcode Command Line Tools are all that is required. You can either install them directly with the following command in the Terminal:

```shell
xcode-select --install
```

It is also strongly recommended that you install [Homebrew](http://brew.sh/). This is a package manager built for OS X that aids in installing other open source packages and dependencies. In most cases, the following command will be just fine for installing [Homebrew](http://brew.sh/):

```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## Installing Ruby

If you use OS X, your system already has Ruby installed. The downside to this is that it is probably an out-of-date version and it is installed in a system-level directory which you should **not** modify as the host Operating System may rely on it for some of its functionality.

You can ignore that default version and instead download and install Ruby yourself in a user-controlled directory that you can modify at will. 
On a recent OS X system, the easiest way you can download and install Ruby is with [Homebrew](http://brew.sh/).

```shell
brew install ruby
```

## Installing Node.js

Similar to Ruby, Node.js is likely already present on your system, however to make sure you are running the latest version we can use [Homebrew](http://brew.sh/) to download and install a recent version. Node.js will also provide a copy of [NPM](https://www.npmjs.com/) which is used for managing some project dependencies.

```shell
brew install node
```
## Install Bundler

[Bundler](http://bundler.io/) is a tool for installing gem dependencies for a project. To use Bundler, which is a Ruby gem, you must install it first.  This is one of the instances where installing a gem globally is helpful, because it is intended to be used outside the context of any specific project, even though it is being used to manage the dependencies within a project:

```shell
gem install bundler
```

Nice work! Your computer should now be ready to run Jekyll-based projects!