Lab organization spreadsheet: 
https://docs.google.com/spreadsheets/d/1pZ8k2EcTM2tkZQf3-LPoJVfRKFxwdH-eekD6CYbWYuU/edit?usp=sharing

Inventory of Electronics in Lab:  
https://elog.lns.mit.edu:8443/Despereaux/44

# Data Taking and Labber [as of 2021/07/26]
The Labber local driver folder is currently synchronized on Dropbox under `Dropbox (MIT)\LNS Quantum Projects\Despereaux\LabberDrivers` folder. In this way any changes can be made remotely through Dropbox and reloading of any Labber drivers would be easy. One drawback is the python cache files `.cpy` are also synced and changed when Labber is running. If people find this annoying then we can move the driver folder to local storage and update drivers by `git pull` commands.

When taking data, the Labber data folder is under `C:\Measurements`. Since there are different on-going projects, currently for each project/cooldown we create a new data folder under Labber preference. Just change the data folder position when taking data for a different project. The `C:\Measurements` folder is echoed to Dropbox `Dropbox (MIT)\LNS Quantum Projects\Despereaux\Measurements` folder via SyncToy manually. To synchronize the data for online use, open up SyncToy to preview paired folder and follow the instructions.

![image](https://github.com/MIT-Despereaux/Despereaux-manual/blob/master/images/Labber.png)

![image](https://github.com/MIT-Despereaux/Despereaux-manual/blob/master/images/SyncToy.png)

Labber instrument server config and measurement editor config should also be saved to corresponding data folders. The default instrument server config is stored under `Dropbox (MIT)\LNS Quantum Projects\DAQ1_PC_Settings_Backup`. It also contains other config files such as the `python` package environments `prod` and `base`. 

# Python
For ease of management we use [miniconda](https://docs.conda.io/en/latest/miniconda.html). `python` executables are callable through PowerShell/Cmd and the `prod` environment is automatically sourced on opening. New packages should only be installed under the `prod` environment. When the `prod` environment is activated, run `conda env export > prod.yml` to backup the environment file.

The `base` environment is only used for hosting and updating `conda`. 

