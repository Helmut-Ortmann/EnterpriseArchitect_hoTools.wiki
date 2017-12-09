# Add-In without Admin privileges

Do you want to install your EA Add-Ins without admin privileges? This article shows you how to make a [WIX](http://wixtoolset.org/) installer which supports a non-admin installation of your EA Add-In. If you already have a WIX installer, you see how to make just a few changes to install your EA-Addin without admin rights.

With [WIX](http://wixtoolset.org/) for creating your *.msi installer file you can make:

-  [Simple non-admin installer](#per-user-installation), per-user installation
   -  Modify your WIX installation with just a few modifications
   -  No admin privileges required
-  [GUI for per-user or per-machine installer](#single-package-authoring), Single Package Authoring
   -  Make your WIX Installation with GUI where you can choose
      - per-user or 
      - per-machine 

## Example GUI

![](images/NoAdminInstall0.png)



# Background

A per-user installation doesn't need any admin privileges. If you want to install your EA Add-In as per-machine installation it is only possible with local admin privileges.

The [Microsoft Installer](https://msdn.microsoft.com/en-gb/library/dd408068.aspx?f=255&MSPPError=-2147217396) can install per-user without admin privileges. No admin install is no backdoor procedure and needs some precautions:

-  Install in 'LocalAppDataFolder'
-  Register Add-In in 'HKMU'
-  Register the DLLs in 'HKCR'
-  Say the installer you want per-user with limited privileges
  - InstallScope='perUser'
  - InstallPrivileges='limited' 
 

# Installations

-  [Per-user installation](#per-user-installation)
-  [GUI for per-user or per-machine installer](#single-package-authoring)

## Per-user installation

The simplest way is to modify your running [WIX](http://wixtoolset.org/) installation to install per-user without admin privileges. Just click on the *.msi file, no dialogue and everything runs smooth.

Have a look at the *.wxs files of [AddinSimpleNoAdminSetup](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddinSimpleNoAdminSetup/Wxs).

My organization is:
- [Product.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Product.wxs) General settings
- [Files.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Files.wxs) Files, Registry-Entries
- [Directories.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Product.wxs) The Directory, usually 'APPLICATIONFOLDER'

### Say: per-user, no admin

![](images/InstallWithoutAdmin1.png)

### Say: Install in LocalAppDataFolder

![](images/InstallWithoutAdmin2.png)

### Say: Installer must choose the right registry location

If you use the registration keys:

- HKMU
- HKCR

the installer will put the registry enters in the correct registry location, per-user or per-machine.

### EA registration
![](images/InstallWithoutAdmin3.png)

### COM DLL - registration

You have to register the COM-dlls with:

    '<RegistryValue Root="HKCR"..'

If you use Heat to collect the registry information you don't have to change anything.

I put the collection of the COM-DLL registry information with Heat in a batch file:
![](images/InstallWithoutAdmin4.png)

### Note

The first installation may need administration privileges because it has to deinstall the old installation.

## Single Package Authoring

Choose during installation with a GUI whether you want to install per-user without admin rights or per-machine.

With WIX and the UI Advanced, you can make a Single Package Authoring. The principles and parts of the WIX implementation you find in [WIX: GUI for per-user and per-machine installation](http://uvinw.com/per-machine-and-per-user-without-UAC-in-WiX/). 

The major steps are:
- Embed and configure WIX UI Advanced (Product.wxs, WixUI_Advanced.wxs)
- Make your texts to help the user installing (Localization.wxl)

### In Action

- Customizable texts in WIX GUI
- Install per-user without admin privileges
- Install per-machine with admin privileges

#### Choose Advanced
![](images/NoAdminInstall1.png)

#### Choose install kind
![](images/NoAdminInstall2.png)

### Building blocks

- [Product.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Product.wxs)
- [Dictionary.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Directories.wxs)
- [Files.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Files.wxs)
- [Collect.bat (get the COM-Component registry information)](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Collect/Collect.bat)
- [WixUI_Advanced.wxs (GUI definition)](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/WixUI_Advanced.wxs)
- [Localization.wxl (the changed texts in GUI)](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Localization.wxl)

### Embed WIX GUI

![](images/NoAdminInstall4.png)


# COM Objects in Add-Ins

You need Microsoft COM Objects for:
-  The root of your Add-In
-  For every Window/Tab you want to integrate in EA 
   -  Repository.AddTab(string TabName, string ProgID)
   -  Repository.AddWindow(string WindowName, string ProgID)

Every COM object your EA Add-In installer has to register. 

For all other dlls there is no need to register COM objecects.

## Register COM objects

You can register your COM objects by:

-  [WIX: Collect register information with WIX Heat](Register with WIX Heat)
-  WIX: Register by yourself
-  During install, dynamic register the COM Cobjects

Each approach has its own pro and cons. I use the solution with WIX Heat because I hope that Heat will abstract me from changes and I haven't to care about details.

### Register with WIX Heat

Heat is a little program which makes a Component Entry for the WIX installation. It is part of [WIX](http://wixtoolset.org/).

Steps:

-  [Identify the DDLs to register](#COM Objects in Add-Ins), I use one DLL for each COM Object
-  [Adapt the Heat collect batch file](#adapt-the-eat-collect-batch-file)
-  [Insert the Component entry in your WIX installation file](#insert-the-component-entry) (e.g files.wxs)
-  [Adapt Component entry](#adapt#component#entry)

#### Adapt the Heat collect batch file

I use the Heat [Collect.bat](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Collect/Collect.bat) to collect all COM object registration information. Each *.wxs file is the component definition to put in the [Files.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Files.wxs) file.

Remember: I put one COM object into one dll-file, one WIX component definition for each COM-object.


#### Insert the Component entry

Insert the collected Component entry 
- From <Component>
- To </Component>

Add a comment before the component entry like:

    <!--
      Update the following line with File Id=: 
      <File Id="filCA8A52E7876A339B3756985923353460" KeyPath="yes"  Name="hoToolsRoot.dll" Source="$(var.hoToolsRoot.TargetPath)" /> 
      by 
      Name="hoToolsRoot.dll" Source="$(var.hoToolsRoot.TargetPath)" />
      Update if Assembly, Visual Studio Version changed
      If you changed assembly version: '[assembly: AssemblyVersion("2.1.4")]' 
      Change all occurences of the version manually in the dll registration
    -->


#### Adapt Component entry

# Tips

Make sure the Component definition in File.Wxs:
- Version = Assembly version of Properties\AssemblyInfo.cs
- File name and source

![](images/NoAdminInstall3.png)


# References

-  [Microsoft: Single Package Authoring](https://msdn.microsoft.com/en-gb/library/dd408068.aspx?f=255&MSPPError=-2147217396)
-  [WIX: GUI for per-user and per-machine installation](http://uvinw.com/per-machine-and-per-user-without-UAC-in-WiX/)
-  [Tutorial, Geert Bellekens: Addin in 10 Minutes](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/)
-  [EA Forum: Distributing Add-Ins with no admin privileges](http://www.sparxsystems.com/forums/smf/index.php?topic=30809.0)
-  [WIX](http://wixtoolset.org/)
-  [DLL registration by yourself](http://www.sparxsystems.com/forums/smf/index.php/topic,30809.msg241338.html#msg241338)
-  [DLL registration by code](http://www.sparxsystems.com/forums/smf/index.php/topic,30809.msg241183.html#msg241183)


