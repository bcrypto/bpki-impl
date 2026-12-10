# BPKI Server Implementation

## Run on Docker

### Docker
Install docker and docker-compose
- Linux
```commandline
$ sudo apt install docker-compose
```
Build docker image:
```
$ docker compose --progress=plain build bpki_ca
```
Start server:
```
$ docker compose up bpki_ca
```

### Connect to server
Client should use URL `http://localhost:5000/bpki/service-name` to connect.
Names of services are related to section 10.2 of BPKI specification.
Additionally service `/healthcheck` is available to check server status,
services `/crl0` and `crl1` are available to get CRLs of Root and Intermediate 
CA, and service `/tsa2` is used for full timestamp response, while `/tsa` is 
used for short requests and responses.  

### Troubleshooting
If you see errors like `$'\r': command not found` you need to set git to use 
LF line endings:
```
git config --global core.autocrlf input
```
And then clear index and rebuild your working directory:
```
git rm --cached -r .
git reset --hard
```
To wipe database settings you can clear docker volume:
```
docker-compose down -v bpki_ca
```

### Database administration on image
Connect to docker image with terminal:
```commandline
docker run -it ca_server_bpki_ca bash
```
Connect to DB on Docker image:
```commandline
psql -h localhost -p 5432 -U docker
```
Initialize DB in psql:
```commandline
# \i  /docker.sql
```

### Database administration from host
Connect to DB on Docker image:
```commandline
psql -h localhost -p 54321 -U docker
```
Initialize DB in psql:
```commandline
# \i  app/user/up.sql
```
Exit from psql:
```commandline
# \q
```


## Run on host

Preparations
------------

### Building Bee2evp. 
See instructions in 
[github.com/bcrypto/bee2evp](https://github.com/bcrypto/bee2evp).

### Install gunicorn. 
See instructions in 
[docs.gunicorn.org](https://docs.gunicorn.org/en/stable/install.html).

### Python $\ge$ 3.6
```
$ pip3 install -r requirements.txt
```

### PostgreSQL.

For installation see instructions in 
[postgreSQL](https://www.postgresql.org/download/).

Create database and change variable `SQLALCHEMY_DATABASE_URI` in `./config.py` 
in the following format 
`postgresql://[user[:password]@][netloc][:port][/dbname]`.

Also check lib `libpq-dev`. If not exists run
```
$ sudo apt-get istall libpq-dev
```

Run `./app/user/up.sql` script for creating table.

### Setup certificates
```
$ bash setup.sh
```

### Local debug server
```commandline
$ python wsgi.py
```