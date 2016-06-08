```
bench switch-to-develop (Optional : Will change your branches to the "develop" branch)
cd frappe-bench
rm config/supervisor.conf
rm config/nginx.conf
sudo service nginx stop
sudo service supervisord stop
bench setup procfile
bench start
```