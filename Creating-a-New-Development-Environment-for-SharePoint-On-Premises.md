### Advantages of the environment we get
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
# Schedule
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
![image](https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAA1QAAAAJDM4MTMwMDE5LTBlMDctNGRkMC1hNjg1LTgzYTZhYzMyMjNjNw.png)
