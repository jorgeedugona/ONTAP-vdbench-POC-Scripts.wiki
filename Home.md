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

  **10.** After all the configuration has been entered, Click on "Save Configuration File" to save the variables.  

  **11.**

  **12.**

  **13.**

  **14.**


