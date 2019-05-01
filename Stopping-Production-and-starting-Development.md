```
cd frappe-bench
bench switch-to-develop (Optional : Will change your branches to the "develop" branch)
rm config/supervisor.conf
rm config/nginx.conf
````
Remove `'restart_supervisor_on_update'` from `sites/common_site_config.json` if it exists
````
sudo service nginx stop
sudo service supervisor stop
bench setup procfile
bench start
```