## Add-In without Admin privileges

Many people are thinking:

-  Installation of an Add-Ins needs admin privileges
-  It's complicate and tricky to make an existing WIX installation working without admin privileges 
-  Installation of COM objects need admin privileges

If you use WIX 3. for creating your *.msi file you can:

-  Modify your running WIX installation with just a few modifications
-  Make your WIX Installation with GUI where you can choose per-user or per -machine (called Single Package Authoring)




### Background

The [Microsoft Installer]((https://msdn.microsoft.com/en-gb/library/dd408068.aspx?f=255&MSPPError=-2147217396)) can install per-user without admin privileges. This is no backdoor procedure and needs some precautions:

-  Install in 'LocalAppDataFolder'
-  Register Add-In in 'HKMU'
-  Register the DLLs in 'HKCR'
-  Say the installer you want per-user with limited privileges
  - InstallScope='perUser'
  - InstallPrivileges='limited' 
 

### Solutions

#### Modify your WIX installation

The simplest way is to modify your running WIX installation to install per-user without admin privilegs.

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

![](images/InstallWithoutAdmin3.png)

You have to register the COM dlls with '<RegistryValue Root="HKCR"..'
If you use Heat to collect the registry information you don#t have to change anything.

I put the collection of the COM-DLL registry information in a batch file:
![](images/InstallWithoutAdmin4.png)


#### Single Package Authoring




### References

-  [Microsoft: Single Package Authoring](https://msdn.microsoft.com/en-gb/library/dd408068.aspx?f=255&MSPPError=-2147217396)
-  [WIX: GUI for per-user and per-machine installation](http://uvinw.com/per-machine-and-per-user-without-UAC-in-WiX/)



