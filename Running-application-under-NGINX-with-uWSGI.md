

Set owner of web application to 'www-data':
`sudo chown www-data birdbox/application`

`sudo apt-get update`

`sudo apt-get install nginx`    
  
Verify that nginx page can be reached by accessing the Raspberry Pi's IP

**Welcome to nginx!**
**If you see this page, the nginx web server is successfully installed and working. Further configuration is required.**

**For online documentation and support please refer to nginx.org.**
**Commercial support is available at nginx.com.**

**Thank you for using nginx.**


## Install uWSGI:
`sudo apt-get install python3-pip`
`sudo pip3 install flask uwsgi`  

Test the installation:
`uwsgi --socket 0.0.0.0:8000 --protocol=http -w application:app`

Verify that the web app is available at <IP>:8000

## Create uWSGI initialization file:

If it gives unrecognized option error, explicitly provide the python plugin by:
`uwsgi --socket 0.0.0.0:8000 --protocol=http --plugin /usr/lib/uwsgi/plugins/python_plugin.so  -w application:app`

The python plugin can be installed manually by
`sudo apt-get install uwsgi-plugin-python`
and verified by
`uwsgi --plugins-list`

