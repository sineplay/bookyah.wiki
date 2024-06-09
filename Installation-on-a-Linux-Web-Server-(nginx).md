# Installation on a Linux Web Server (nginx)

If you already have a web server running on nginx, this guide will walk you through setting up BOOKYAH as its own service that will run on your server.

## Prerequisites

- Python 3.8 or later
- Python virtual environment module (python-venv)
- Mail server
- nginx

## Installation

### Prepare BOOKYAH

1. Either clone BOOKYAH from GitHub:<br>```git clone https://github.com/sineplay/bookyah.git```<br>or download the ZIP and extract it to a directory on your server.
2. Navigate to your BOOKYAH directory:<br>```cd path/to/BOOKYAH```<br>For the rest of this guide, we'll refer to the BOOKYAH directory as "BOOKYAH/".
3. Create a Python virtual environment:<br>```python3 -m venv venv```
4. Activate the virtual environment:<br>```source venv/bin/activate```
5. Install the packages required for BOOKYAH using **pip**:<br>```pip install -r requirements.txt```
6. Install Gunicorn (or another WSGI server, if preferred, but this guide assumes you are using Gunicorn):<br>```pip install gunicorn```
7. Navigate to the *mycal* subdirectory:<br>```cd BOOKYAH/mycal```
8. Rename .env.example to .env:<br>```mv .env.example .env```
9. Update .env with your own values. For additional steps on generating a secret key, see README.md.
10. If running in production, navigate to the BOOKYAH/mycal/mycal directory, and in settings.py, update "DEBUG = True" to "DEBUG = False"
11. Also in static.py, after the line:<br>```STATIC_URL = '/static/'```<br>Add the following line:<br>```STATIC_ROOT = os.path.join(BASE_DIR, 'collected_static')```
12. Navigate to BOOKYAH/mycal
13. Migrate the database:<br>```python manage.py migrate```
14. Collect static files:<br>```python manage.py collectstatic```
15. Grant the group **nginx** permission to read and execute files in the BOOKYAH directory:<br>```sudo chown -R :nginx /BOOKYAH/```<br>```sudo chmod -R 755 /BOOKYAH/```

### Configure nginx

1. Create a new file under /etc/nginx/conf.d/ named for the domain at which you'll host BOOKYAH, such as *yourdomain.example.com.conf*:
```
server {
    listen 80;
    server_name yourdomain.example.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /static/ {
        alias /BOOKYAH/collected_static/;
    }
}
```
2. Start, or restart (if already running), nginx:<br>```sudo systemctl enable nginx```<br>```sudo systemctl start nginx```
3. Start BOOKYAH with Gunicorn (adjust the number of workers as needed, depending on workload):<br>```gunicorn --workers 3 mycal.wsgi:application```

Be sure that your DNS is pointing your domain to the server's IP address.

### Configure Gunicorn as a service

To have BOOKYAH start automatically when your server starts, you can set up Gunicorn to run as a service on your web server.

1. Open a new service file in the /etc/systemd/system/ directory with your preferred text editor, and name it **bookyah_gunicorn.service**.
2. Add the following content to the file:
```
[Unit]
Description=gunicorn daemon for BOOKYAH
After=network.target

[Service]
User=nginx
Group=nginx
WorkingDirectory=/BOOKYAH/mycal
Environment="PYTHONPATH=/BOOKYAH/mycal"
ExecStart=/BOOKYAH/venv/bin/python /BOOKYAH/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:8000 mycal.wsgi:application

[Install]
WantedBy=multi-user.target
```
3. Enable the service:<br>```sudo systemctl enable bookyah_gunicorn.service```
4. Start the service:<br>```sudo systemctl start bookyah_gunicorn.service```
5. Verify that the service is running:<br>```sudo systemctl status bookyah_gunicorn.service```

## SELinux configuration (optional)

If you use SELinux, policies may have to be configured properly to allow various traffic and file interactions.

Allow nginx to write to db.sqlite3:
```
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/BOOKYAH/mycal/db.sqlite3"
sudo restorecon -v /BOOKYAH/mycal/db.sqlite3
```

## Conclusion

If all goes well, BOOKYAH should now be accessible at the domain you used. There may be alterations needed with these steps, depending on your environment.