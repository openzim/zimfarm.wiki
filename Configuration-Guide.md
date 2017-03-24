Prerequisite:

- Ubuntu 16.04
- Python 3.5.2
  - virtualenv
  - python3-pip 
  - python3-dev
- Nginx

`sudo apt-get install python3-pip python3-dev nginx git`

### Python Virtual Environment

1. Install virtualenv using pip: 
    
    `sudo pip install virtualenv`

2. Create a virtualenv and activate it (you may use your own name instead of `venv`)
    
    `virtualenv venv`

    `source venv/bin/activate`

3. Install `uwsgi`, `flask`, `Celery` inside venv:

   `pip3 install uwsgi flask Celery`

### Clone zim farm repo

`git clone https://github.com/kiwix/zimfarm.git`

## Setup flask

### Modify Socket File Location (optional)

In uWSGI configuration file (zimfarm.ini), you could modify value of `socket` to change socket file location.

### Update & Register Systemd Unit File

In `zimfarm.service`, update `Environment`, `WorkingDirectory`, `ExecStart` to the correct location.

Move this file to `/etc/systemd/system/`

Start service using `sudo systemctl start zimfarm`
or enable service using `sudo systemctl enable zimfarm` (so it auto-start on boot)

## Setup Nginx

## Setup RabbitMQ

`sudo apt-get install rabbitmq-server`

The server is started as a daemon `rabbitmq ` [Ref](http://www.rabbitmq.com/install-debian.html#running-debian)

### Setup RabbitMQ [ref](http://docs.celeryproject.org/en/latest/getting-started/brokers/rabbitmq.html#setting-up-rabbitmq)

`sudo rabbitmqctl add_user zimfarm zimfarm_pass`

`sudo rabbitmqctl add_vhost zimfarm_vhost`

tags? user_premission?

### Reference:

[How To Serve Flask Applications with uWSGI and Nginx on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-uwsgi-and-nginx-on-ubuntu-14-04)

[How To Set Up uWSGI and Nginx to Serve Python Apps on CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-set-up-uwsgi-and-nginx-to-serve-python-apps-on-centos-7)

[systemd man page](https://www.freedesktop.org/software/systemd/man/systemd.service.html)