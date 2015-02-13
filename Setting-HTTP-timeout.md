Update bench config

	bench config http_timeout <integer>
	bench setup supervisor
	bench setup nginx

Restart services (as root)

	supervisorctl reload
	service nginx reload

