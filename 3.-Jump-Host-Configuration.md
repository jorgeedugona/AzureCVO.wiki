  **15.** Creation status of all VMs (JumpHost and Linux Workers) can be monitored with Get-Job cmdlet or in the Azure Portal. <br />

### Azure Portal with OCCM <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image15.png" alt="Main Menu"/>
</p>

  **16.** After completion, ****"JHvdbench.rdp"**** file is created to access the Jump Host. Open the file rdp.<br />

### JHvdbench.rdp File <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image14.png" alt="Main Menu"/>
</p>

  **17.** Enter Username (netappcvo) and Password (Netapp1!). (Note: Ignore the Domain, username in the below pic)  <br />

### JumpHost Login <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image16.png" alt="Main Menu"/>
</p>

  **18.**  Accept the certificate.  <br />

###  Certificate <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image17.png" alt="Main Menu"/>
</p>

  **19.**  Turn off "Enhanced Security Configuration" to download some packages require to configure vdbench.

### <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image18.png" alt="Main Menu"/>
</p>

 **20.** Download the below packages: <br /> 

* .zip file of the vdbench binaries (the binaries can be downloaded from the Oracle website, an account with Oracle is needed). <br />
[http://www.oracle.com/technetwork/server-storage/vdbench-downloads-1901681.html](http://www.oracle.com/technetwork/server-storage/vdbench-downloads-1901681.html)

* Download Powershell 5.1, and install the upgrade. A reboot will be needed <br />
[https://www.microsoft.com/en-us/download/details.aspx?id=54616](https://www.microsoft.com/en-us/download/details.aspx?id=54616)

### PowerShell 5.1 Installation <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image20.png" alt="PowerShell 5.1 Installation"/>
</p>

### PowerShell 5.1 Installation <br />
<p align="center">
  <img src="https://github.com/jorgeedugona/AzureCVO/blob/master/Images/Image21.png" alt="PowerShell 5.1 Installation"/>
</p>

* After installing PoSH 5.1 and rebooting the Jump Host, download NetApp Powershell toolkit 9.6. <br /> 
[https://mysupport.netapp.com/tools/download/ECMLP2310788DT.html?productID=61926&pcfContentID=ECMLP2310788](https://mysupport.netapp.com/tools/download/ECMLP2310788DT.html?productID=61926&pcfContentID=ECMLP2310788)

* Download POC-Toolkit-1.5. <br />
[https://github.com/jorgeedugona/AzureCVO/raw/master/POC-Toolkit-1.5.zip](https://github.com/jorgeedugona/AzureCVO/raw/master/POC-Toolkit-1.5.zip)
