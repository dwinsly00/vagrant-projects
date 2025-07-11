Vagrant.configure("2") do |config|
  config.ssh.insert_key = false
  config.vm.synced_folder ".", "/vagrant"

  # Load .env values if present
  env_file = File.expand_path(".env")
  if File.exist?(env_file)
    File.readlines(env_file).each do |line|
      key, value = line.strip.split('=', 2)
      ENV[key] = value if key && value
    end
  end

  # Set default RAM and CPU values from .env or fallback
  default_ram = (ENV["DEFAULT_RAM"] || "8192").to_i
  default_cpus = (ENV["DEFAULT_CPUS"] || "4").to_i

  # Define a list of all the boxes to provision
  boxes = [
    {
     name: :ubuntu,
     box: "ubuntu/focal64",
     hostname: "ubuntu.vmex.us",
     disk: 200 * 1024,
     gui: false,
     ports: []
    },
    {
     name: :oraclelinux,
     box: "generic/oracle8",
     hostname: "oracle.vmex.us",
     disk: 50 * 1024,
     gui: false,
     ports: []
    },
    {
     name: :redhat,
     box: "generic/rhel8",
     hostname: "redhat.vmex.us",
     disk: 40 * 1024,
     gui: false,
     ports: []
    },
    {
     name: :fedora,
     box: "generic/fedora38",
     hostname: "fedora.vmex.us",
     disk: 30 * 1024,
     gui: false,
     ports: []
    },
    {
     name: :centos,
     box: "generic/centos8",
     hostname: "centos.vmex.us",
     disk: 20 * 1024,
     gui: false,
     ports: []
    },
    {
     name: :debian,
     box: "debian/bullseye64",
     hostname: "debian.vmex.us",
     disk: 10 * 1024,
     gui: false,
     ports: []
    },
    {
     name: :oraclelinux9,
     box: "oraclelinux/9",
     box_url: "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/9.json",
     hostname: "oraclelinux9.vmex.us",
     disk: 50 * 1024,
     gui: false,
     ports: []
    },
    {
     name: :windows11,
     box: "gusztavvargadr/windows-11",
     hostname: "win11",
     disk: 60 * 1024,
     gui: true,
     ports: [
             { guest: 3389, host: 53389 },
             { guest: 5985, host: 55985 },
             { guest: 5986, host: 55986 },
             { guest: 22, host: 2222 }
            ]
    }
  ]

  boxes.each do |b|
    config.vm.define b[:name] do |vm|
      vm.vm.box = b[:box]
      vm.vm.hostname = b[:hostname]
      vm.vm.network :private_network, type: "dhcp"
      vm.vm.network :public_network, bridge: true
      vm.vm.synced_folder "./synced/#{b[:name]}", "/srv/#{b[:name]}", create: true

      b[:ports]&.each do |port|
        vm.vm.network "forwarded_port", guest: port[:guest], host: port[:host], auto_correct: true
      end

      vm.vm.provider :virtualbox do |vb|
        vb.memory = default_ram
        vb.cpus = default_cpus
        vb.gui = b[:gui] || false
        vb.name = b[:hostname].upcase

        disk_file = File.expand_path("#{b[:name]}_disk1.vdi")
        unless File.exist?(disk_file)
          vb.customize ['createhd', '--filename', disk_file, '--size', b[:disk], '--format', 'VDI']
        end

        vb.customize ['storageattach', :id, '--storagectl', 'SATA Controller', '--port', 1, '--device', 0, '--type', 'hdd', '--medium', disk_file]
      end

      unless b[:name] == :windows11
        vm.vm.provision "shell", inline: <<-SHELL
        echo 'root:kikla' | sudo chpasswd
        adduser students
        echo 'students:solution' | sudo chpasswd
        echo 'LC_CTYPE=en_US.UTF-8' >> /etc/environment

        apt-get update -y || dnf -y update || yum -y update
        apt-get install -y git docker.io cockpit fail2ban || dnf -y install git docker cockpit fail2ban || yum -y install git docker cockpit fail2ban

        systemctl enable docker --now
        systemctl enable cockpit.socket --now
        systemctl enable fail2ban --now

        ip a | grep 'inet ' | grep -v 127 | awk '{print $2}'
        echo "Snapshot-ready: base setup complete."
        SHELL
      end
    end
  end
end
