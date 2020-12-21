## Setting Up VM

**Confidential Computing DC-Series VM [Preview]** By Microsoft Azure Compute

Protect your data while its in use by running secure enclaves on v1 DC-series virtual machines. 

Step 1 

- Sign up on Azure and create an active subscription i.e. not a free plan

Step 2

- Navigate to [https://azuremarketplace.microsoft.com/en-us/marketplace/apps/microsoft-azure-compute.confidentialcompute?tab=Overview](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/microsoft-azure-compute.confidentialcompute?tab=Overview)
- Select Get it Now. This will redirect you to Azure Portal
- Azure Confidential Computing (Virtual Machine) - **Ensure that your business-critical data is secured while in use, by leveraging Azure’s leading confidential infrastructure, tools, and SDK.**Take security to the next level and protect data while it's processed in the cloud by using secure enclaves. These enclaves are used to fully encrypt your data, and take Microsoft out of the Trusted Computing Base (TCB). This template will allow you to deploy the newest family of virtual machines that enable confidential computing features. With just a few configurations and a single-click deployment, you can build secure enclave-based applications to run inside of the virtual machine to protect your data and code, end-to-end. The DCsV2-Series Virtual Machines are backed by the latest generation of Intel Xeon processors with Intel SGX technology. It is recommended that you deploy DCsv2 VMs for a greater selection of VM sizes, higher EPC (Enclave Page Cache), and a higher level of support.

Also, depending on the application you wish to run in the TEE, you may need to rather deploy a Linux VM instead of a Windows VM e.g. for running Enigma's SafeTrace application, a Linux VM is the preferred option.

## Remote Login Configuration

### **Remote Desktop Protocol (RDP) Access**

- Once deployed, enable remote login via RDP. By default, inbound connections to the VM are denied and you will not be able to make an RDP connection to a VM in Azure because the RDP port is not opened in the network security group. To resolve this, you will need to create a security rule:
    - In Azure Portal > Virtual Machines > Settings > Networking > Add Inbound Port Rule:

        **Priority**: 300

        **Name**: Port_3389

        **Port(Destination)**: 3389

        **Protocol**: TCP

        **Source**: Any

        **Destinations**: Any

        **Action**: Allow

    - Once the rule is saved, download the RDP file and RDP (e.g. using Microsoft Remote Desktop) e.g. IP_ADDRESS:3389. However RDP is propertary for Windows
    - [https://www.codeproject.com/Articles/682949/Installing-Ubuntu-VM-in-Azure](https://www.codeproject.com/Articles/682949/Installing-Ubuntu-VM-in-Azure)
    - [https://www.codeproject.com/Articles/682948/Remote-desktop-connection-to-Ubuntu-VM-in-the-Azur](https://www.codeproject.com/Articles/682948/Remote-desktop-connection-to-Ubuntu-VM-in-the-Azur)

### **Secure Shell Access (SSH)**

- Most Linux VMs in Azure do not have a desktop environment installed by default. Linux VMs are commonly managed using SSH connections rather than a desktop environment. There are various desktop environments in Linux that you can choose. Depending on your choice of desktop environment, it may consume one to 2 GB of disk space, and take 5 to 10 minutes to install and configure all the required packages.
- Comand for ssh via terminal

    ```jsx
    $ssh [azureuser@myvm.westus.cloudapp.azure.com]
    ```

- When a new VM is created on Azure, by-default the Protocol TCP on Port 22 is Disabled. This will not let you SSH into the VM either from Azure’s Cloud Shell or external access from a Mac Terminal or Putty.
- In Azure Portal > Virtual Machines > Settings > Networking > Add Inbound Port Rule:

    **Priority**: 330

    **Name**: Port_22

    **Port(Destination)**: 22

    **Protocol**: TCP

    **Source**: Any

    **Destinations**: Any

    **Action**: Allow


**SSH Access on MacOS**

MAC Terminal can serve as SSH client out of the box. 

- Format of SSH command:

    ```jsx
    $ssh -p port myName@hostname 
    $ssh -l myName -p port hostname
    $ssh <username>@<ip address>
    ```

- Plain Command:

    ```jsx
    $ssh -i <private key path> <username>@<ip address>
    ```

- Verbose Command:

    ```jsx
    $ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no <username>@<ip address>
    ```

- Alternative shortcut for the above is:

    ```jsx
    $ssh <username>@<ip address>
    ```

- After logging in via SSH, make sure your package lists are all up to date:

    ```jsx
    $sudo apt-get update 
    ```

- Other - Alternatively you can open the Terminal > Shell > New Remote Connection > SSH

### Other - Expected Errors

**SSH into Azure VM**

- Could not resolve hostname USERNAME:IP Address: nodename nor servname provided, or not known
    - After entering SSH command on MacOs terminal - Could not resolve hostname USERNAME:IP Address: nodename nor servname provided, or not known.
    - Possible solution is to update DNS configuration instead of using your ISP's default e.g. [https://developers.google.com/speed/public-dns/docs/using](https://developers.google.com/speed/public-dns/docs/using)

The Google Public DNS IP addresses (IPv4) are as follows:

- 8.8.8.8
- 8.8.4.4

The Google Public DNS IPv6 addresses are as follows:

- 2001:4860:4860::8888
- 2001:4860:4860::8844