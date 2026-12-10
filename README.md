# vagrant-testbed V2

![License](https://img.shields.io/badge/license-MIT-green)

A generic Alpine Linux 3.8 box with Docker set up as a personal testing environment.

> **Important Notice (HCP Vagrant Retirement):** HashiCorp is retiring the HCP Vagrant registry (formerly Vagrant Cloud) on **December 31, 2026**. Old HCP Vagrant / Vagrant Cloud links will no longer serve hosted boxes after that date. This repository now serves `metadata.json` via GitHub Pages and hosts `vagrant.box` as a GitHub Release asset.

## Requirements

1. VirtualBox
2. Vagrant

## Quick Start

Point Vagrant to the hosted `metadata.json` manifest on GitHub Pages (which downloads `vagrant.box` from GitHub Releases):

```bash
vagrant box add [https://erickills.github.io/vagrant-testbed/metadata.json](https://erickills.github.io/vagrant-testbed/metadata.json)
vagrant init
vagrant up
```

Or set config.vm.box_url directly in your Vagrantfile:

```
Vagrant.configure("2") do |config|
  config.vm.box = "erickills/testbed"
  config.vm.box_url = "https://erickills.github.io/vagrant-testbed/metadata.json"
end

```
