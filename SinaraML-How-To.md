# Update SinaraML server images (ML, CV and experimental)
Update SinaraML CLI if necessary:
```bash
pip install --upgrade sinaraml
```
Update server with the following command (Choose ML or CV in process):
```bash
sinara server update
```
If you want to update expermimental images run:
```bash
sinara server update --experimental
```
Recreate the server:
```
sinara server remove
sinara server create
```

# Create SinaraML server with experimental features
Update SinaraML CLI if necessary:
```bash
pip install --upgrade sinaraml
```
Use --experimental option with server update and create commands for example:
```bash
sinara server update --experimental
sinara server remove
sinara server create --experimental
```

# Reset SinaraML Server

Reset is an operation which removes the server and its data (optionally) and creates a new server with exact same parameters.
You can use reset in case server environment is broken to the point, where you can't fix it and need to start from scratch, but with the same parameters and environment as in old server.

Run the following command to get the list of SinaraML servers
```
sinara server list
```
In the list find the server you want to reset. For example **jovyan-single-use**

- If the server Status is "Removed" you can reset it using "server create --fromConfig ..." command provided (example):
``` bash
sinara server create --fromConfig /home/qazxc321/.sinaraml/trash_bin/servers/jovyan-single-use.20240318-163637/server.json
```


- Otherwise, you need to remove the server first:

While removing a server you can either keep or remove the data stored in your work and data folders. Here is how:
## Remove server and KEEP all data and work folders intact
To remove the **jovyan-single-use** server run:
``` bash
sinara server remove --instanceName jovyan-single-use
```
## OR Remove the server and WIPE all data  in work, data and tmp folders
To remove the **jovyan-single-use** server run:
``` bash
sinara server remove --instanceName personal_public_desktop --withVolumes y
```

After removal CLI will display the following message with the server reset command (example):
``` bash
Sinara server jovyan-single-use removed.
To create it again use command:
**sinara server create --from_config /home/user/.sinaraml/trash_bin/servers/jovyan-single-use.20240318-115129/server.json**
```

Next, use the command provided by CLI on removal to create server again with the same parameters (example):
``` bash
sinara server create --from_config /home/user/.sinaraml/trash_bin/servers/jovyan-single-use.20240318-115129/server.json
```

# Coexist multiple SinaraML servers on single machine
**Main scenario: Only one server is running at time, but you can create and have many active servers.**

Remarks:
 - You can run multiple servers at same time at your own risk (especially when using GPU enabled servers).
 - After reset server will start running on the new SinaraML server image.

# Advanced Sinara CLI usage
## Mount folders on host to sinara server
When you need to edit notebooks and other files in your sinara server's work folder outside the server (from the host machine) - you should use Basic run mode:
1. Create a new sinara server, and specify a Basic run mode:
```
sinara server create --runMode b
```
During creation you should be asked to input a path to root folder, where your files will be stored. Folder can be anywhere on your host machine, for example
```
Please, choose jovyan Root folder path (data, work and tmp will be created there): ~/mysinara/
```
where ~/mysinara/ is a folder, where the following 3 subfolders will be created and mounted to the sinara server:
```
~/mysinara/work
~/mysinara/data
~/mysinara/tmp
```
> [!IMPORTANT]
Path to root folder shoud be either absolute or relative, for example:<br>
:white_check_mark: ~/mysinara/<br>
:white_check_mark: /home/testuser/mysinara<br>
:white_check_mark: ./mysinara<br>
:x: mysinara<br>
:x: mysinara/<br>

## Run second server on the same host
To run the second server on the same host you should use --instanceName argument:
```
sinara server create --instanceName mysecondserver
sinara server run --instanceName mysecondserver
```
Server will be available on port 8889:
```
http://{your_vm_ip}:8889
```

## Run servers with different platforms on same host
When you need to run a new sinara server with different platform use --platform argument
```
sinara server create --platform my_platform
sinara server run --platform my_platform
```
You don't need to specify platform to start / stop or remove a server - it will be detected automatically