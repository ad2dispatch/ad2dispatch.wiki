## Install System Package Requirements

`sudo apt install libmysqlclient-dev python3-dev python3-pip`

## Set up project

```git clone https://github.com/ad2dispatch/ad2dispatch.git
cd ad2dispatch
pip3 install --user virtualenv
virtualenv -p python3 venv
source venv/bin/activate
pip install -r ad2dispatch/requirements.txt
```

At this point you will need to set up a local MySQL instance, or MySQL Docker, or something and modify your env_setup.sh

## Initialize Project

```
source venv/bin/activate
source env_setup.sh
python manage.py migrate
python manage.py createsuperuser
```

## Access Project

```
source venv/bin/activate
source env_setup.sh
python manage.py runserver
```