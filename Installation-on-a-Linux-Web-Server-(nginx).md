# Installation on a Linux Web Server (nginx)

If you already have a web server running on nginx, this guide will walk you through setting up BOOKYAH as its own service that will run on your server.

## Prerequisites

- Python 3.8 or later
- Python virtual environment module (python-venv)
- Mail server
- nginx

## Installation

### Prepare BOOKYAH

1. Either clone BOOKYAH from GitHub<br>```git clone https://github.com/sineplay/bookyah.git```<br>or download the ZIP and extract it to a directory on your server.
2. Navigate to your BOOKYAH directory<br>```cd path/to/BOOKYAH```<br>For the rest of this guide, we'll refer to the BOOKYAH directory as "BOOKYAH/".
3. Create a Python virtual environment<br>```python3 -m venv venv```
4. Activate the virtual environment<br>```source venv/bin/activate```
5. Install the required packages using `pip`<br>```pip install -r requirements.txt```
6. Navigate to the `mycal` subdirectory<br>```cd BOOKYAH/mycal```
7. Rename .env.example to .env<br>```mv .env.example .env```
8. Update .env with your own values. For additional steps on generating a secret key, see README.md.
9. If running in production, navigate to the BOOKYAH/mycal/mycal directory of BOOKYAH, and in settings.py, update "DEBUG = True" to "DEBUG = False"
10. Navigate to BOOKYAH/mycal
11. Migrate the database<br>```python manage.py migrate```
12. Collect static files<br>```python manage.py collectstatic```

### Configure nginx

1. Create a new file under /etc/nginx/conf.d/ named for the domain at which you'll host BOOKYAH, such as `yourdomain.example.com.conf`.

TO BE CONTINUED...