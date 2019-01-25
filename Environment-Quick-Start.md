## Install System Package Requirements

`sudo apt install libmysqlclient-dev python3-dev python3-pip`

## Set up project

```
$ git clone https://github.com/ad2dispatch/ad2dispatch.git
$ cd ad2dispatch
$ pip3 install --user virtualenv
$ virtualenv -p python3 venv
(venv) $ source venv/bin/activate
(venv) $ pip install -r ad2dispatch/requirements.txt
```

## Setup mysql docker container

```
(venv) $ docker build . -t ad2dispatch_db:latest
(venv) $ docker run --rm -d -v $(pwd)/mysql:/var/lib/mysql -p 127.0.0.1:3306:3306 ad2dispatch_db # May take a minute to init container after creation
```

### Setup the django environment

```
(venv) $ python manage.py migrate # create database schema for app
(venv) $ python manage.py loaddata seed # seed the database with basic data
(venv) $ python manage.py runserver
```

At this point you should be able to access the project on http://localhost:8000