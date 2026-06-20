# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box_check_update = false
  config.vm.box = "ubuntu/focal64"

  config.vm.define :webapps do |webapps|
    webapps.vm.hostname = "webapps"
    webapps.vm.network :private_network, ip: "192.168.100.2"
    webapps.vm.provider :virtualbox do |vb|
      vb.customize ["modifyvm", :id, "--uart1", "0x3F8", "4"]
      vb.customize ["modifyvm", :id, "--uartmode1", "file", File::NULL]
      vb.customize ["modifyvm", :id, "--memory", "1024"]
      vb.customize ["modifyvm", :id, "--cpus", "1"]
    end
    webapps.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/webapps.yml"
      ansible.become = true
    end
  end

  config.vm.define :database1 do |db1|
    db1.vm.hostname = "database1"
    db1.vm.network :private_network, ip: "192.168.100.3"
    db1.vm.provider :virtualbox do |vb|
      vb.customize ["modifyvm", :id, "--uart1", "0x3F8", "4"]
      vb.customize ["modifyvm", :id, "--uartmode1", "file", File::NULL]
      vb.customize ["modifyvm", :id, "--memory", "1024"]
      vb.customize ["modifyvm", :id, "--cpus", "1"]
    end
    db1.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/postgresql-cluster.yml"
      ansible.become = true
    end
  end
  

  config.vm.define :database2 do |db2|
    db2.vm.hostname = "database2"
    db2.vm.network :private_network, ip: "192.168.100.4"
    db2.vm.provider :virtualbox do |vb|
      vb.customize ["modifyvm", :id, "--uart1", "0x3F8", "4"]
      vb.customize ["modifyvm", :id, "--uartmode1", "file", File::NULL]
      vb.customize ["modifyvm", :id, "--memory", "1024"]
      vb.customize ["modifyvm", :id, "--cpus", "1"]
    end
    db2.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/postgresql-cluster.yml"
      ansible.become = true
    end
  end
  

  config.vm.define :database3 do |db3|
    db3.vm.hostname = "database3"
    db3.vm.network :private_network, ip: "192.168.100.5"
    db3.vm.provider :virtualbox do |vb|
      vb.customize ["modifyvm", :id, "--uart1", "0x3F8", "4"]
      vb.customize ["modifyvm", :id, "--uartmode1", "file", File::NULL]
      vb.customize ["modifyvm", :id, "--memory", "1024"]
      vb.customize ["modifyvm", :id, "--cpus", "1"]
    end
    db3.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/postgresql-cluster.yml"
      ansible.become = true
    end
  end
  
end
