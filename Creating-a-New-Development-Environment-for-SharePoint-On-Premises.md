# Advantages of the environment you get
* Separate system accounts to encounter hidden bugs, which is similar to production installations
* Active Directory in place, which is also 'must have' in production and it is therefore better for debugging
* Easy to apply further configuration changes with updating DSC. You can start with existing configuration declaration and then grow it to something more specific according to your demands.
* Using humble Azure resources.
* You can go crazy with your SharePoint experiments and if you screw it up, just install a new one, not a big deal.
# Requirements
* MSDN subscription. If you don't have it, please sort this out before going through this guide.
* Client (administrative) machine is running WMI 5.0 or higher.
# Assumptions
* You do not have a domain yet so the part of the procedure is creating a new one.
# Considerations
* It is preferable to have multiple SharePoint machines. This will come in handy at least for running different versions of the SharePoint. There is always a variety of versions that you would like to develop your components for. Furthermore, often developers are challenged to migrate the solution from one version of the SharePoint to another. Specifically, I use different machines with SharePoint Server 2016, SharePoint Server 2013, SharePoint Foundation 2013, SharePoint Server 2010. Note that particular installation guide will however focus on installing only one machine although the environment that will be installed will be ready to onboard other machines in the future.
* It is better to avoid installing any applications on domain controller (DC) since domain controller's security policy is different to normal server. Additionally, it will be faster to install further machines. For example, if you run some fatal experiment with the SharePoint, you will be able to create a new SharePoint machine in existing domain. In this scenario we therefore install active directory on a separate machine.
* There is no strong reason for having separate database and SharePoint machines. In this scenario both SQL Server and SharePoint Server are installed on the same node.
# Schedule
* Preparation and planning ~10 min
* Creating new machines ~10 min
* Starting configuration deployment on DC ~5 min
* Waiting until Active Directory is promoted ~1 hour
* Starting configuration deployment on SharePoint box ~5 min
* Waiting until SharePoint is installed ~2 hours

Use this timing to plan your work on other tasks when automates are working.
# Step #1, Preparing the compiling machine
During this scenario we will run some scripts on your client device. We will call it "compiling machine". Compiling machine may be any one that you will use for editing and compiling the configuration in PowerShell.

Сopy [Scripts](https://github.com/shurick81/SharePoint-Developer-Environment/tree/master/AzureMachines) to your machine.
You can also clone the repo or fork it if you want to dive into this deeper.
If you have done it right, should observe the following structure on your developer machine in the Azure folder:

![image](https://user-images.githubusercontent.com/11289124/29239581-c1ff1228-7f5a-11e7-9bb3-b72a4bacb57f.png)

On compiling machine start the PowerShell window with administrative permissions and CD to the Azure folder:

![image](https://user-images.githubusercontent.com/11289124/29239653-f7c8259c-7f5b-11e7-890d-4cc5d6ced9f2.png)

Then run the following commands:

    Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force
    Install-Module -Name xRemoteDesktopAdmin -Force
    Install-Module -Name xActiveDirectory -Force
    Install-Module -Name xSystemSecurity -Force
    Install-Module -Name xDSCDomainJoin -Force
    Install-Module -Name xNetworking -Force
    Install-Module -Name xSQLServer -Force
    Install-Module -Name xCredSSP -Force
    Install-Module -Name SharePointDSC -Force
    Install-Module -Name xWebAdministration -Force

This will allow compiling configuration. While it's installing let's do some other useful things.
Before deployment, we need to plan a few simple details:
1. Active directory domain name. It may be sensible to finish it with 'local' at the end. In this article we are deploying 'lab5.local' but you can come up with your own and update the 'DomainName' parameter in 'configparameters.psd1'.
2. DC machine name. In this article it will be 'lab5dc1' but feel free to make up your own and update the 'DCMachineName' in in 'configparameters.psd1'.
3. SharePoint (and SQL) machine name. Similarly, update 'SP2016EntDevMachineName' parameter.
# Creating virtual machines
We will only create the one domain controller and the one SharePoint box. Later on you will be able to create more SharePoint and other machines.

Let's start with the domain controller machine.

1. Open Azure Portal and click **"+"** on the left navigation pane
2. Type 'windows server 2016 datacenter'. Select a template:

![image](https://user-images.githubusercontent.com/11289124/29239740-d9e74e52-7f5d-11e7-96be-8c6a034b51b6.png)

3. Click *Create* below the form.
4. Set the name for the new machine. It must be the same as you specify in 'DCMachineName' parameter.
5. Choose *HDD* or *SSD* depending on your wallet.
6. Enter a local administrator that will also become a domain admin.
7. Update following part of the 'configparameters.ps1' on the compiling machine accordingly:

DomainAdminUserName = "dauser1"

DomainAdminPassword = "123$%^qweRTY"

![image](https://user-images.githubusercontent.com/11289124/29240218-38511882-7f69-11e7-8454-01d88f52814a.png)

8. Click *OK*
9. On the size selection form click *View all*.
10. Then choose the size you need. 'A1 Basic' was tested for this purpose:

![image](https://user-images.githubusercontent.com/11289124/29240820-6f4b201a-7f75-11e7-8143-778b6b003308.png)

I chose not to use managed disks to be able to select cheaper Storage account (not a premium one):

![image](https://user-images.githubusercontent.com/11289124/29240830-8e823144-7f75-11e7-89ae-bee231f40008.png)

Select the network and subnet and make sure that when you create a SharePoint virtual machine, you use the very same settings so these machines can interact with each other.
Click *OK* to confirm virtual machine settings.
Review the configuration and click *Purchase*.

![image](https://user-images.githubusercontent.com/11289124/29240919-7be3a566-7f77-11e7-9640-9b62742399c6.png)

While the DC machine is getting ready (3-6 mins), it is time to create the SharePoint machine.
11. Again, type windows server 2016 datacenter. However, another template must be used this time:

![image](https://user-images.githubusercontent.com/11289124/29240945-2c0bb1d6-7f78-11e7-8e47-4ab800999a13.png)

12. Make sure you apply the very same name that you specified in configuration parameters.

![image](https://user-images.githubusercontent.com/11289124/29240966-962a07de-7f78-11e7-9556-c7a53de3faf6.png)

13. Also double check you use the same network and subnet as you applied to the domain controller.
14. User name and password can be anything, but you need to remember them or write them down so you are able to reach the machine with this local account. You only will need this credential once, when running configuration. Afterwards you will use domain account _spadm for all administrative and development purposes.
15. As for the size, it's up to you although the scenario was tested with 'D11_V2':

![image](https://user-images.githubusercontent.com/11289124/29240971-aa3d5afa-7f78-11e7-9acd-fe08774c568e.png)

By this moment the DC machine might be ready. If it's not, it's going to be ready very soon. Once it is, we can start...

# Applying desired configuration
1. Now you can connect to it via RDP by pressing on *Connect* button in Azure Portal:

![image](https://user-images.githubusercontent.com/11289124/29240984-187ea352-7f79-11e7-94e8-75e21c8f2dbe.png)

2. You need to use the same login and password that you specified when created domain controller machine.

![image](https://user-images.githubusercontent.com/11289124/29240996-68d7b76c-7f79-11e7-98ab-5fc91885fe86.png)
 
3. Caution: this machine may seem a bit slow (because it costs about nothing). However, you will only notice this when configuring. It should not affect the performance when you will use the system.
4. On the domain controller RDP start PowerShell window with administrative permissions and

run following commands:

    Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force
    Install-Module -Name xActiveDirectory -Force
    Install-Module -Name xRemoteDesktopAdmin -Force
While it's installing...

5. Go back to Azure portal and open *Network interfaces* for the DC virtual machine:

![image](https://user-images.githubusercontent.com/11289124/29241018-ccaade22-7f79-11e7-8556-7a0211527a56.png)

6. Take a look at the private IP address. In my case it is 10.1.0.7.
7. Open the 'configparemeters.psd1' file on compiling machine and update 'DomainControllerIP' parameter with the IP address.
8. Since you already opened the file in editor, by the way update the product key for SharePoint. The one from GitHub is just a trial key which might be not the best choice for your purposes.

9. Run the 'SPDomainDevEnv.ps1' script on the compiling machine.

![image](https://user-images.githubusercontent.com/11289124/29241049-3e17c566-7f7a-11e7-86f3-473d286ddbfa.png)

This will generate a SPDomainDevEnv subfolder with mof files:

![image](https://user-images.githubusercontent.com/11289124/29241052-5782df9a-7f7a-11e7-8e3f-cb7a39d5e98f.png)

10. Copy the files to clipboard.
11. Go to the domain controller RDP again, create c:\spdevenv folder and paste the files there.
12. In the domain controller PowerShell

type the following commands:

    Set-DscLocalConfigurationManager c:\spdevenv
    Start-DscConfiguration c:\spdevenv -Verbose -Wait

![image](https://user-images.githubusercontent.com/11289124/29241066-8792f2b0-7f7a-11e7-9a40-20db31d8dfde.png)

Now you can work on some other tasks for a while. Configuration Manager will install all the necessary features and other settings. While it's processing you can see something like this:

![image](https://user-images.githubusercontent.com/11289124/29241072-9cb6fce0-7f7a-11e7-9729-490852ffc52d.png)

In the virtual machine task manager and in the Azure overview section you can see that it's working hard to deliver you the best it can:

![image](https://user-images.githubusercontent.com/11289124/29241073-b198c152-7f7a-11e7-812f-90e2a1f9405b.png)

![image](https://user-images.githubusercontent.com/11289124/29241106-78d7c2f4-7f7b-11e7-8a79-bfb27ef476a1.png)

Configuration manager will reboot the machine when it's necessary.
When it was tested, the server was automatically rebooted in one hour after running the configuration. 
After machine is restarted you can open it via RDP again and run following script to monitor the installation:

    do {
        Start-Sleep -Seconds 10;
        $dsclcm = Get-DscLocalConfigurationManager
        "Current LCMState is $($dsclcm.LCMState)"
    } while ( $dsclcm.LCMState -eq "Busy" )
    Get-Date
    Get-DscLocalConfigurationManager
    If ( $dsclcm.LCMState -eq "Idle" )
    {
        Write-Host "Configuration is complete!"
    }
    If ( $dsclcm.LCMState -eq "PendingConfiguration" )
    {
        Start-DscConfiguration -UseExisting -Verbose -Wait
    }
If you want to change the configuration, update the mof file on the server and then run

    Start-DscConfiguration c:\spdevenv -Verbose -Wait -Force
When the domain controller is finally installed you can make sure that domain and system accounts are in place:

![image](https://user-images.githubusercontent.com/11289124/29241135-48d39d20-7f7c-11e7-87fa-ef12c9ca67e9.png)

# SharePoint node provisioning
Now it's time to finish SharePoint node installation:
1. Open it with RDP via the name and password you entered when creating the SharePoint virtual machine.
2. On this machine, open PowerShell window with administrative permissions and

install necessary modules:

    Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force
    Install-Module -Name xSystemSecurity -Force
    Install-Module -Name xDSCDomainJoin -Force
    Install-Module -Name xNetworking -Force
    Install-Module -Name xSQLServer -Force
    Install-Module -Name xCredSSP -Force
    Install-Module -Name SharePointDSC -Force
    Install-Module -Name xWebAdministration -Force

3. While it's installing, prepare the folder structure with installation media:
* "C" drive
  * "Install" folder
    * "SQL 2016" folder with files extracted from iso-image.
    * "SQL SMS 17.1" folder with management studio files. Again, files must be extracted.
    * "SharePoint 2016" folder with extracted files from SharePoint iso-image.

It should look like this:

![image](https://user-images.githubusercontent.com/11289124/29241162-f80e89b2-7f7c-11e7-98a3-fe52e063fe6f.png)

![image](https://user-images.githubusercontent.com/11289124/29241164-02ee0664-7f7d-11e7-89f8-44743370d808.png)

![image](https://user-images.githubusercontent.com/11289124/29241167-0eccf9e0-7f7d-11e7-982c-b36bc4427e81.png)

4. Check the name of the network interface:

![image](https://user-images.githubusercontent.com/11289124/29241170-24f8e2ec-7f7d-11e7-80eb-d765ba72c950.png)

5. Update it in the configuration data file, configparemeters.psd1

6. Then run 'SP2016EntDevEnv.ps1' on the compiling machine. It will generate the SP2016EntDevEnv folder with mof files.
7. Copy mof files for SharePoint box in c:\spdevenv
8. In the SharePoint machine's PowerShell window

run the following commands:

    New-Item -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings\ZoneMap\Domains\lab5.local\sp2016entdev" -Name $safeHost -ItemType Leaf -Force | Out-Null
    New-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings\ZoneMap\Domains\lab5.local\sp2016entdev" -Name "HTTP" -value "1" -PropertyType dword -Force | Out-Null
    Set-DscLocalConfigurationManager c:\spdevenv
    Start-DscConfiguration c:\spdevenv -Verbose -Wait
The first two commands are meant to add the web site to intranet zone so that you client applications won't request your credentials when you work with SharePoint.
Server will reboot itself very soon after running the configuration. Then it will reboot a few times more during a few hours. When this scenario was tested, the timing of the configuration was like this:

![image](https://user-images.githubusercontent.com/11289124/29241184-94940b86-7f7d-11e7-93c9-58996787944a.png)

After the server reboots itself for the first time, you need to login with a domain account (lab5\_spadm).
You can monitor the configuration state with the same scripts as you used for the DC.
When it's complete, you can start using this installation.
You can open central administration:

![image](https://user-images.githubusercontent.com/11289124/29241187-a39fcc78-7f7d-11e7-8275-9a3c47879a27.png)

Or open the following URL to use a new team site: http://sp2016entdev.lab5.local

![image](https://user-images.githubusercontent.com/11289124/29241197-bdc90eb6-7f7d-11e7-925d-e1bccc859578.png)
