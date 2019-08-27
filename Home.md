Welcome to the PoSH Scripts to deploy CVO in Azure wiki!
### To run the Script: 

  **1.** Download "**Azure_CVO.ps1**", "**Variables.ps1**" and "**Azure_CVO_Functions.psm1**".  <br />

  **2.** Open an ISE PowerShell window and open "**Variables.ps1**" to check the variables.  <br />

### Variables File <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image02.png" alt="Main Menu"/>
</p>

  **3.** Open a PowerShell console and execute the  "**Azure_CVO.ps1**" file.  <br />

### Execution PoSH Script <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image01.png" alt="Main Menu"/>
</p>

  **4.** Sign into your Azure Account.  <br />

### Azure Account <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image03.png" alt="Main Menu"/>
</p>

   **5.** Select your PAYG Azure Subscription and chick OK.  <br />

### Select PAYS Subscription <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image05.png" alt="Main Menu"/>
</p>

  **6.** PoSH script will create all the objects required to run CVO in Azure (e.g. Resource Group, Virtual Networks, Security Rules, Windows JumpHost, Linux Workers).  <br />

### Azure_CVO.ps1 Running... <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image06.png" alt="Main Menu"/>
</p>

  **7.** Check the creation status of the JUMPHOST and Linux(s) workers with the command "**Get-Job**" file.  <br />

### Main Menu Image <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image07.png" alt="Main Menu"/>
</p>

  **8.** Check the progress using the Azure portal   "**Azure_CVO.ps1**" file.  <br />

### Azure Portal <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image08.png" alt="Main Menu"/>
</p>

### Whilst the VMs are being deployed, Continue with [OCCM Deployment](https://github.com/jorgeedugona/AzureCVO/wiki/OCCM-deployment)
