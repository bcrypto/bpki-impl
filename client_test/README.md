# BPKI Client Implementation

## Initialization

### Create virtual environment for Python
```
$ python3 -m venv venv
$ source venv/bin/activate
```
### Install dependencies
```
$ pip install requests
```
### Setup OpenSSL + Bee2evp environment
```
$ source ../../path/to/bee2evp/scripts/env.sh
```
### Run setup script
```
bash setup.sh
```
### Set client OpenSSL config
Change path to Bee2evp library in the fie `openssl.cfg` (item `dynamic_path` in 
`[bee2evp_section]`).
