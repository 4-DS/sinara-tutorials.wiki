# WSL check
Check if WSL is installed. In PowerShell terminal run
```
wsl --version
```
If it is not installed - use guide at https://learn.microsoft.com/en-us/windows/wsl/install to install

# WSL Distribution check
Ensure Ubuntu distribution is installed:

![Ubuntu WSL Launcher](https://github.com/4-DS/sinara-tutorials/blob/main/images/wsl_ubuntu.png "Ubuntu WSL Launcher")

If it is not - install it using Microsoft Store or Powershell

Choose one of the Ubuntu versions from Microsoft Store at https://canonical-ubuntu-wsl.readthedocs-hosted.com/en/latest/reference/distributions/ and install it using link provided on the page

Ensure that Ubuntu distribution is WSL2: https://learn.microsoft.com/en-us/windows/wsl/install#upgrade-version-from-wsl-1-to-wsl-2

# Python in Ubuntu check
Ensure your default python is python 3. In WSL terminal run
```
python --version
```
If version is below 3 - use the following command to install python 3:
```
sudo apt-get install python3 python3-pip python-is-python3
```

Check if python is installed and working. In WSL terminal run
```
python --version
```
Should display python version installed

Check if pip is installed and working. In WSL terminal run
```
pip --version
```
Should display pip version installed


# Docker WSL integration check
Check if WSL integration with Ubuntu distribution is enabled. Go to **Docker Desktop -> Settings -> Resources -> WSL Integration**

![Docker Settings](https://github.com/4-DS/sinara-tutorials/blob/main/images/docker_settings.png "Docker Settings")

Enable integration with your Ubuntu distribution as shown on screenshoot above (disribution name may vary)

Check if Docker CLI is available in Ubuntu. In WSL terminal run
```
docker --version
```

Check if your WSL user has sufficient permissions to use docker. In WSL terminal run
```
docker images
```
Should display images list (may be empty). No errors should be displayed

# Unzip utility check
Ensure unzip is installed in Ubuntu. In WSL terminal run
```
unzip --version
```
Should display unzip version. If you encounter "Unkown command" error (or similar error) install unzip utility using command
```
sudo apt-get install unzip
```