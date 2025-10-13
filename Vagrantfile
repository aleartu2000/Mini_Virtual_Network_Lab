# Vagrant file configuration
Vagrant.configure("2") do |config|

	# define dns server machine
	config.vm.define "dns-server" do |dns-server|
		dns-server.vm.box = "ubuntu/trusty64"
		dns-server.vm.box_version = "20191107.0.0"

	end

	# define web-server machine
	config.vm.define "web-server" do |web-server|
		web-server.vm.box = "ubuntu/trusty64"
		web-server.vm.box_version = "20191107.0.0"
	end

	# define database-server machine
	config.vm.define "db-server" do |db-server|
		db-server.vm.box = "ubuntu/trusty64"
		db-server.vm.box_version = "20191107.0.0"
	end

end
