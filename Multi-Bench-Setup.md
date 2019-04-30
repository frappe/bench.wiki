A Multi-Bench setup allows you to have multiple code bases and configurations on the same system. Creating a new bench is very straightforward, you just need to run : 

`bench init [bench-name]`, preferably in your home directory and let it install dependencies. 

When you create a new bench, it will automatically use different ports from the existing bench. For example, if you are accessing your site from localhost:8000 on your first bench, then the second bench's port can be set as 8001. 

The biggest advantage to a multibench setup is that you can have different kinds of setups, i.e Development and Production on the same system. A multi-production / multi-development setup is also fine. 

For production setup you will have to run `bench setup nginx` after creating a new site.

Note: 
1) If a new site is automatically created in primary bench,then remove file name frappe_bench_dir in /etc/.
2) If server port doesn't change from 8000, then change it manually in nginx.conf and supervisor.conf
3) for redis, change redis port in /sites/common_site_config.json and run following command
   * bench setup socketio
   * bench setup redis
   * service nginx reload
   * supervisorctl reload