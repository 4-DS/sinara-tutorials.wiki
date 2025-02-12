# Prerequisites for Linux
1. Docker is running
2. Python 3.6+ installed
3. Unzip installed
4. Git installed

## 1. Check if Docker is running.
In terminal execute:
```
docker --version
```
You should get installed docker version, for example:\
```bash
Docker version 24.0.6, build ed223bc
```

Check if user has sufficient permissions to use docker. In terminal execute:
```
docker images
```
Should display images list (may be empty). No errors should be displayed.

## 2. Python 3.6+ installed.
In terminal execute:
```bash
python --version
```
You should get installed python version (should be later then 3.6), for example:
```bash
Python 3.10.12
```
Check pip version by executing:
```bash
pip --version
```
You should get:
```bash
pip 22.0.2 from /usr/lib/python3/dist-packages/pip (python 3.10)
```

## 3. Check if Unzip installed.
In terminal execute:
```bash
unzip --version
```
You should get installed Unzip version, for example:
```bash
UnZip 6.00 of 20 April 2009, by Debian. Original by Info-ZIP.
....
```

## 4. Check if Git installed.
In terminal execute:
```bash
git --version
```
You should get installed Git version, for example:
```bash
git version 2.42.0
```