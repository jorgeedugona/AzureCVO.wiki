  **9.** OCCM can be deployed whilst the VMs are being created, go to [cloud.netapp.com](cloud.netapp.com) create an account if you don't have one already. Select Azure to host OCCM.  <br />
  
### Select Azure to deploy OCCM (OnCommand Cloud Manager) <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image09.png" alt="Main Menu"/>
</p>

  **10.** Enter Name of the instance (e.g. OCCMadmin), Username (e.g. netappcvo) and Password.  <br />

### OCCM, Username and Password <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image10.png" alt="Main Menu"/>
</p>

  **11.** Select Subscription, Location and ****"NetApp-RG-vdbench"**** as an existing Resource Group. Remember, the Resource Group was created by the script.  <br />

### OCCM Configuration <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image11.png" alt="Main Menu"/>
</p>

  **12.** Select ****"NetApp-VNet-vdbench"**** as Virtual Network, ****"FrontEndSubnet"**** as Subnet and enable the public IP. Again, Vnet and subnet were created by the script.  <br />

### OCCM Network Configuration <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image12.png" alt="Main Menu"/>
</p>

  **13.** Select ****"NSG-FrontEnd"**** as an existing security group.  <br />

### Main Menu Image <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image13.png" alt="Main Menu"/>
</p>

  **14.** Finish and launch OCCM, check the deployment status in Azure portal  "**Azure_CVO.ps1**" file.  <br />

### Main Menu Image <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image15.png" alt="Main Menu"/>
</p>
