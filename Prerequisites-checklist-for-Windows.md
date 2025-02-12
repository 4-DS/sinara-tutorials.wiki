# Prerequisites for Windows
1. Ubuntu installed 
2. Docker Desktop is running
3. Python 3.6+ installed in Ubuntu
4. Unzip installed in Ubuntu
5. Git installed in Ubuntu



## 1. Check if Ubuntu installed.
Press Start menu button and start typing 'Ubuntu'. You should see following program.
![Ubuntu WSL Launcher](https://github.com/4-DS/sinara-tutorials/blob/main/images/wsl_ubuntu.png "Ubuntu WSL Launcher")

[Installation manual](https://learn.microsoft.com/en-us/windows/wsl/install-manual)


## 2. Check if Docker Desktop is running.
You should see Docker Desktop icon in the system tray.

Also go to following Docker Desktop settings and ensure that Ubuntu integration option is on.
Go to **Docker Desktop -> Settings -> Resources -> WSL Integration**

![Docker Settings](https://github.com/4-DS/sinara-tutorials/blob/main/images/docker_settings.png "Docker Settings")

Check if Docker CLI is available in Ubuntu. In Ubuntu terminal execute:
```
docker --version
```
You should see version, for example:
```bash
Docker version 26.0.0, build 2ae903e
```

In Ubuntu terminal execute:
```
docker images
```
Should display images list (may be empty). No errors should be displayed.

[Docker Desktop Install manual](https://www.docker.com/products/docker-desktop)

## 3. Check if Python 3.6+ installed in Ubuntu.
In Ubuntu terminal execute:

```bash
python --version
```
You should get (version should be later then 3.6):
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

## 4. Check if Unzip installed in Ubuntu.
In Ubuntu terminal execute:
```bash
unzip --version
```
You should get installed Unzip version, for example:
```bash
UnZip 6.00 of 20 April 2009, by Debian. Original by Info-ZIP.
....
```

## 5. Check if Git installed in Ubuntu.
In Ubuntu terminal execute:
```bash
git --version
```
You should get installed Git version, for example:
```bash
git version 2.42.0.windows.2
```