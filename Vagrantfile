# -*- mode: ruby -*-
# vim: set ft=ruby :

MACHINES = {
  :inetRouter => {
    :box_name => "ubuntu-26",
    :vm_name => "inetRouter",
    :net => [
      ["192.168.255.1", 2, "255.255.255.252", "router-net"],
      ["192.168.50.10", 8, "255.255.255.0",   nil],
    ]
  },

  :centralRouter => {
    :box_name => "ubuntu-26",
    :vm_name => "centralRouter",
    :net => [
      ["192.168.255.2", 2, "255.255.255.252", "router-net"],
      ["192.168.0.1",   3, "255.255.255.240", "dir-net"],
      ["192.168.0.33",  4, "255.255.255.240", "hw-net"],
      ["192.168.0.65",  5, "255.255.255.192", "mgt-net"],
      ["192.168.255.9", 6, "255.255.255.252", "office1-central"],
      ["192.168.255.5", 7, "255.255.255.252", "office2-central"],
      ["192.168.50.11", 8, "255.255.255.0",   nil],
    ]
  },

  :centralServer => {
    :box_name => "ubuntu-26",
    :vm_name => "centralServer",
    :net => [
      ["192.168.0.2",   2, "255.255.255.240", "dir-net"],
      ["192.168.50.12", 8, "255.255.255.0",   nil],
    ]
  },

  :office1Router => {
    :box_name => "ubuntu-26",
    :vm_name => "office1Router",
    :net => [
      ["192.168.255.10", 2, "255.255.255.252", "office1-central"],
      ["192.168.2.129",  3, "255.255.255.192", "managers-net"],
    ]
  },

  :office1Server => {
    :box_name => "ubuntu-26",
    :vm_name => "office1Server",
    :net => [
      ["192.168.2.130", 2, "255.255.255.192", "managers-net"],
    ]
  },

  :office2Router => {
    :box_name => "ubuntu-26",
    :vm_name => "office2Router",
    :net => [
      ["192.168.255.6", 2, "255.255.255.252", "office2-central"],
      ["192.168.1.1",   3, "255.255.255.128", "dev2-net"],
    ]
  },

  :office2Server => {
    :box_name => "ubuntu-26",
    :vm_name => "office2Server",
    :net => [
      ["192.168.1.2",   2, "255.255.255.128", "dev2-net"],
    ]
  }
}

Vagrant.configure("2") do |config|
  MACHINES.each do |boxname, boxconfig|
    config.vm.define boxname do |box|
      box.vm.box = boxconfig[:box_name]
      box.vm.host_name = boxconfig[:vm_name]
      box.vm.boot_timeout = 600

      box.vm.provider "virtualbox" do |v|
        v.memory = 512
        v.cpus = 1
        v.customize ["modifyvm", :id, "--paravirtprovider", "minimal"]
        v.customize ["modifyvm", :id, "--audio-enabled", "off"]
        v.customize ["modifyvm", :id, "--usb", "off"]
      end

      boxconfig[:net].each do |ipconf|
        net_opts = { ip: ipconf[0], adapter: ipconf[1], netmask: ipconf[2] }
        net_opts[:virtualbox__intnet] = ipconf[3] unless ipconf[3].nil?
        box.vm.network "private_network", **net_opts
      end

      box.vm.provision "shell", inline: <<-SHELL
        mkdir -p ~root/.ssh
        cp ~vagrant/.ssh/auth* ~root/.ssh
      SHELL
    end
  end
end
