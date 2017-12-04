## Add-In without Admin privileges

Many people are thinking:

-  Installation of an Add-Ins needs admin privileges
-  It's complicated and tricky to make an existing WIX installation working without admin privileges 
-  Installation of COM objects require admin privileges

If you use WIX 3. for creating your *.msi file you can:

-  [Modify your running WIX installation with just a few modifications](#Modify-your-WIX-installation)
-  [Make your WIX Installation with GUI where you can choose per-user or per -machine (called Single Package Authoring)](#Single-Package-Authoring)

to get a per-user install working without admin privileges. 




### Background

The [Microsoft Installer]((https://msdn.microsoft.com/en-gb/library/dd408068.aspx?f=255&MSPPError=-2147217396)) can install per-user without admin privileges. No admin install is no backdoor procedure and needs some precautions:

-  Install in 'LocalAppDataFolder'
-  Register Add-In in 'HKMU'
-  Register the DLLs in 'HKCR'
-  Say the installer you want per-user with limited privileges
  - InstallScope='perUser'
  - InstallPrivileges='limited' 
 

### Solutions

#### Modify your WIX installation

The simplest way is to modify your running WIX installation to install per-user without admin privileges.

Have a look in [AddinSimpleNoAdminSetup](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddinSimpleNoAdminSetup/Wxs).

My organization is:
- [Product.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Product.wxs) General settings
- [Files.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Files.wxs) Files, Registry-Entries
- [Directories.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Product.wxs) The Directory, usuallaly 'APPLICATIONFOLDER'

##### Say: per-user, no admin

![](images/InstallWithoutAdmin1.png)

##### Say: Install in LocalAppDataFolder

![](images/InstallWithoutAdmin2.png)

##### Say: Installer must choose the right registry location

###### EA registration
![](images/InstallWithoutAdmin3.png)

###### COM DLL - registration

You have to register the COM-dlls with:

    '<RegistryValue Root="HKCR"..'

If you use Heat to collect the registry information you don't have to change anything.

I put the collection of the COM-DLL registry information in a batch file:
![](images/InstallWithoutAdmin4.png)

##### Note

The first installation may need administration privileges because it has to deinstall.

#### Single Package Authoring

With WIX and the UI Advanced, you can make a Single Package Authoring. The principles and parts of the WIX implementation you find in [WIX: GUI for per-user and per-machine installation](http://uvinw.com/per-machine-and-per-user-without-UAC-in-WiX/). 

The major steps are:
- Embed and configure WIX UI Advanced (Product.wxs, WixUI_Advanced.wxs)
- Make your texts to help the user installing (Localization.wxl)

#### In Action

- Customizable texts in WIX GUI
- Install per-user without admin privileges
- Install per-machine with admin privileges

##### Choose Advanced
![](images/NoAdminInstall1.png)

##### Choose install kind
![](images/NoAdminInstall2.png)

#### Building blocks

- [Product.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Product.wxs)
- [Dictionary.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Directories.wxs)
- [Files.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Files.wxs)
- [Collect.bat (get the COM-Component registry informations)](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Collect/Collect.bat)
- [WixUI_Advanced.wxs (GUI definition)](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/WixUI_Advanced.wxs)
- [Localization.wxl (the changed texts in GUI)](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Localization.wxl)

##### Embed WIX GUI

![](images/NoAdminInstall4.png)

#### Tips

Make sure the Component definition in File.Wxs:
- Version = Assembly version of Properties\AssemblyInfo.cs
- File name and source

![](images/NoAdminInstall3.png)


### References

-  [Microsoft: Single Package Authoring](https://msdn.microsoft.com/en-gb/library/dd408068.aspx?f=255&MSPPError=-2147217396)
-  [WIX: GUI for per-user and per-machine installation](http://uvinw.com/per-machine-and-per-user-without-UAC-in-WiX/)
-  [Tutorial, Geert Bellekens: Addin in 10 Minutes](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/)



