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

1. Open Azure Portal and click '+' on the left navigation pane
2. Type 'windows server 2016 datacenter'. Select a template:

![image](https://user-images.githubusercontent.com/11289124/29239740-d9e74e52-7f5d-11e7-96be-8c6a034b51b6.png)

3. Click 'Create' below the form.
4. Set the name for the new machine. It must be the same as you specify in 'DCMachineName' parameter.
5. Choose 'HDD' or 'SSD' depending on your wallet.
6. Enter a local administrator that will also become a domain admin.
7. Update following part of the 'configparameters.ps1' on the compiling machine accordingly:
    DomainAdminUserName = "dauser1"
    DomainAdminPassword = "123$%^qweRTY"

![image](https://user-images.githubusercontent.com/11289124/29240218-38511882-7f69-11e7-8454-01d88f52814a.png)

8. Click OK
9. On the size selection form click View all,