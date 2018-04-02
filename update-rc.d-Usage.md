update-rc.d usage:

	update-rc.d [-n] [-f] name remove
	update-rc.d [-n] name defaults
	update-rc.d [-n] name
	update-rc.d [-n] name disable|enable [ S|2|3|4|5 ]

	sudo update-rc.d redis-server disable

	sudo update-rc.d redis-server enable

	sudo service --status-all
	# ==>
	 [ + ]  acpi-fakekey
	 [ - ]  acpi-support
	 [ + ]  acpid
	 [ ? ]  alsa-utils
	 [ - ]  anacron
	...

http://blog.teeceepee.com/blog/2013/12/30/remove-unnecessary-auto-start-services/