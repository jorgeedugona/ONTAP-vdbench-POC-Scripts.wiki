# Welcome to the NetApp PowerShell POC-Scripts wiki!

### To run the Script: 

  **1.** Download "**vdbench.ps1**" and "**Functions-A200.psm1**" to the Windows JumpHost.  <br />


  **2.** Right Click on "**vdbench.ps1**", and select "**Run with PowerShell**". The main menu will pop up.  <br />

### Main Menu Image <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/POC-Scripts/blob/readme-edits/Images/MainMenu.JPG?raw=true" alt="Main Menu"/>
</p>


  **3.** Click on "**Run**", to check and to install the prerequisites needed to run the script. The JumpHost will need to be **rebooted** couple of times. **Posh-SSH** and **PowerCLI** modules can be install as part of the prechecks if the jumpHost has internet access.   <br />
  
  **4.** After Reboot, relaunch "**vdbench.ps1**" and click on "**Run**" in the main menu to check that the prerequisites are installed successfully. if this is the case the below message should show up in the PowerShell console. Otherwise the installation can be done manually.  <br />

## Running the Prerequisites.  <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/POC-Scripts/blob/readme-edits/Images/RunPreRequesites.JPG?raw=true" alt="Prerequisites"/>
</p>

  **5.** Click on "**Generate**", to create and save a configuration file. It is possible to **import** an existing configuration file in the window.  <br /> 

  **6.** Populate all the VMWare variables needed to run the script. (e.g VMware Cluster, MTU, Number of VMs per server)
 
### Configuration VMWare <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/POC-Scripts/blob/readme-edits/Images/ConfigFileVMWare.JPG?raw=true" alt="Configuration VMWare"/>
</p>

  **7.** Click on "**ESXi Host**" drop-down, to enter the name of the ESXi servers.

  **8.** Click on "**vdbench VMs**" drop-down, to enter the network configuration of the VM workers.  
 
### Configuration VMWare Hosts/VMs <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/POC-Scripts/blob/readme-edits/Images/ConfigFileVMWare01.JPG?raw=true" alt="Configuration VMWare Hosts/VMs"/>
</p>

  **9.** Click on "**SVM Configuration**" drop-down, to enter all SVM variables needed to run the script. (e.g Name, IP Address for the LIFS, Gateway, Netmask)

### Configuration SVM <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/POC-Scripts/blob/readme-edits/Images/ConfigFileSVM.JPG?raw=true" alt="Configuration SVM"/>
</p>

  **10.** After all the configuration has been entered, Click on "**Save Configuration File**" to save the variables in a JSON file. 

  **11.** Click on "**Import**", to import the information saved in the config file to the PowerShell session. Check the console to see that all the information was imported correctly. If there is a mistake Click on "**Generate**" and "**Import Existing Configuration File**" to do the corrections. 

### Import Configuration File <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/POC-Scripts/blob/readme-edits/Images/ImportConfigFile.JPG?raw=true" alt="Import Configuration File"/>
</p>

  **12.** Click on "**Deploy**", to launch the deployment of the vdbnench environment. The messages that are popping up in the console can be used as guidance.

### Execution of the Configuration File <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/POC-Scripts/blob/readme-edits/Images/ScriptRunning.JPG?raw=true" alt="Execution of the Configuration File"/>
</p>
     
  **13.** After the deployment has been successful, **check that the right number of VMs have been created in VCenter and also check System Manager to see that all volumes have been also created**. by default 4 volumes are created per VM. (e.g 16 Volumes for 4 VMs)

  **14.** Open SSH session to all VMs workers, and check that the NFS export named **SharedFiles** is mounted by issuing the command **"`df`"** (Check the below pic).

  **15.** **(ONLY for NFS)**  Check that each VM worker has 4 data NFS volumes mounted. Issue the command **"`df`"**

### NFS data Volumes and NFS export (SharedFiles) that contains all the config files to run vdbench <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/POC-Scripts/blob/readme-edits/Images/dfNFS.JPG?raw=true" alt="NFS export"/>
</p>

  **16.** **(ONLY for FCP and iSCSI)** Open SSH session to one VM workers, and check that each VM worker has 4 LUNs/RDMs mounted. Issue the command **"`ls -l /dev/sd*`"**

### iSCSI/FCP that contains all the config files to run vdbench <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/POC-Scripts/blob/readme-edits/Images/FCP&iSCSI.JPG?raw=true" alt="iSCSI&FCP LUNs"/>
</p>


  **17.**  Open SSH session to any worker and go to **"`/root/SharedFiles/vdbench/< Protocol >`"** folder (e.g for NFS "`/root/SharedFiles/vdbench/nfs/`" ) and issue **“`vdbench -f < workload definitions >`”** to start the performance test (e.g `vdbench -f 00-aff-basic-test-nfs`).


### Execute vdbench <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/POC-Scripts/blob/readme-edits/Images/runvdbench.JPG?raw=true" alt="to run vdbench"/>
</p>

  
  **18.** To decommission the environment click on **"Delete"**, and select the configuration file that was used to do the deployment. 


