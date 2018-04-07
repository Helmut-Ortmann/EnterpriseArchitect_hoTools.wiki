# Install Add-In without Admin privileges

Do you want to install your EA Add-Ins without admin privileges? This article shows you how to make a [WIX](http://wixtoolset.org/) installer which supports a non-admin installation of your EA Add-In. If you already have a WIX installer, you see how to make just a few changes to install your EA-Addin without admin rights.

There is also a mini Add-In Visual Studio Solution, [hoAddinTemplate](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/AddInWithoutAdmin), to have a simple running example to start from.

![](images/hoAddinTemplateMenuFile.png)


You may also check:

-  [hoAddinTemplate, Install Add-In with or without Admin privileges](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/AddInWithoutAdmin)
-  [EXPloring EA Non-admin installation of AddIns](https://exploringea.com/2016/05/26/non-admin-installation-of-addins/)
-  [Tutorial, Geert Bellekens: Addin in 10 Minutes](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/).

All here described you can see in hoTools projects:

-  [hoAddinTemplate, Install Add-In wit or without Admin privileges](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/AddInWithoutAdmin)
-  [AddInSimpleNoAdminSetup](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddinSimpleNoAdminSetup)
-  [Setup](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/Setup)

With [WIX](http://wixtoolset.org/) for creating your *.msi installer file you can make:

-  [Simple non-admin installer](#per-user-installation), per-user installation
   -  Modify your WIX installation with just a few modifications
   -  No admin privileges required
   -  No dialogue, just click and eberything runs almost invisible
-  [GUI](#single-package-authoring) for per-user or per-machine installer, Single Package Authoring
   -  Make your WIX Installation with GUI where you can choose
      - per-user or 
      - per-machine 

## Example GUI

If you use [GUI](#single-package-authoring) for per-user or per-machine installer, Single Package Authoring:

![](images/NoAdminInstall0.png)

If you use [Simple non-admin installer](#per-user-installation), per-user installation, you see nothing.



# Background

A per-user installation doesn't need any admin privileges. If you want to install your EA Add-In as per-machine installation this is only possible with local admin privileges.

The [Microsoft Installer](https://msdn.microsoft.com/en-gb/library/dd408068.aspx?f=255&MSPPError=-2147217396), Single Package Authoring, can install per-user without admin privileges. No admin install needs some precautions:

-  Install in 'LocalAppDataFolder'
-  Register Add-In in 'HKMU'
-  Register the DLLs in 'HKCR'
-  Say the installer you want per-user with limited privileges
   -  InstallScope='perUser'
   -  InstallPrivileges='limited' 
 
## Make it easy

Here you find a lot of explanations. Usually you:
-  Adapt [Product.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Product.wxs) with a few information
-  Add your components/ files to your [file.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Files.wxs)
-  Add your default install folder to [directories.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Directories.wxs)
-  Don't touch (just takeover or don't use, only used for GUI solution, Single Authoring Package)
   -    [GUI in WixUI_Advanced.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/WixUI_Advanced.wxs)
   -    [Localization.wxl](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Localization.wxl)


# Installations

-  [Per-user installation](#per-user-installation), just click, and your Add-In installs smoothly
-  [GUI for per-user or per-machine installer](#single-package-authoring), Single Package Authoring

## Per-user installation

The simplest way is to modify your running [WIX](http://wixtoolset.org/) installation to install per-user without admin privileges. Just click on the *.msi file, no dialogue and everything runs smoothly.

Have a look at the *.wxs files of [AddinSimpleNoAdminSetup](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/tree/master/AddinSimpleNoAdminSetup/Wxs).

My organization is:
- [Product.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Product.wxs) General settings
- [Files.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Files.wxs) Files, Registry-Entries, dll registration
- [Directories.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Product.wxs) The Directory, usually 'APPLICATIONFOLDER'

### Say: per-user, no admin

In [Product.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Product.wxs):

![](images/InstallWithoutAdmin1.png)

### Say: Install in LocalAppDataFolder

In [Directories.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Directories.wxs):
![](images/InstallWithoutAdmin2.png)

### Say: Installer must choose the right registry location

In [Files.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddinSimpleNoAdminSetup/Wxs/Files.wxs)

If you use the registration keys:

- HKMU: Register your Add-In by EA
- HKCR: Register your COM Objects, if you use Heat/[Collect.bat](#adapt-the-heat-collect-batch-file) Heat takes care of it

the installer will put the registry enters into the correct registry location, per-user or per-machine.

### EA registration

![](images/InstallWithoutAdmin3.png)

### COM DLL - registration

You have to register the [COM-dlls](#com-objects-in-add-ins) with:

    '<RegistryValue Root="HKCR"..'

If you use Heat to [collect](#adapt-the-heat-collect-batch-file) the registry information you don't have to change anything.

I put the collection of the COM-DLL registry information with Heat in a batch file:
![](images/InstallWithoutAdmin4.png)

### Note

The first installation may need administration privileges because it has to deinstall the old installation.

## Single Package Authoring

Choose during installation with a GUI whether you want to install per-user without admin rights or per-machine.

With WIX and the UI Advanced, you can make a Single Package Authoring. The principles and parts of the WIX implementation you find in [WIX: GUI for per-user and per-machine installation](http://uvinw.com/per-machine-and-per-user-without-UAC-in-WiX/). 

The major steps are:
- Embed and configure WIX UI Advanced ([Product.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Product.wxs)
   - No need to change [WixUI_Advanced.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/WixUI_Advanced.wxs))
- Optional: Make your texts to help the user to install your Add-In, [Localization.wxl](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Localization.wxl)

### Installtion in Action

- Customizable texts in WIX GUI via [Localization.wxl](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Localization.wxl)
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

Usually you just have to link this file from [Product.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Product.wxs).

See [WixUI_Advanced.wxs (GUI definition)](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/WixUI_Advanced.wxs)

#### Integrate GUI via Product.wxs


Make sure the following properties are set in [Product.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Product.wxs), (defining the installation location):

-    &lt;?define Manufacturer="ho" ?>
-    &lt;?define ProductName="hoTools" ?>

results in installation folder: 

- ho\hoTools\

**Integration of GUI:**

![](images/NoAdminInstall4.png)


# COM Objects in Add-Ins

You need Microsoft COM Objects for:
-  The root of your Add-In
-  For every Window/Tab you want to integrate in EA 
   -  Repository.AddTab(string TabName, string ProgID), [see Repository Methods](http://sparxsystems.com/enterprise_architect_user_guide/13.0/automation/repository3.html)
   -  Repository.AddWindow(string WindowName, string ProgID), [see Repository Methods](http://sparxsystems.com/enterprise_architect_user_guide/13.0/automation/repository3.html)

You have to register every COM object with your EA Add-In installer. 

For all other dlls there is no need to register COM objects.

There are a lot of traps to fall into and I also fall into them. Usualy I copy an existing solution like [AddInSimple](AddInSimple) or hoTools and change it. You find further information:

-  [Add-Ins tips](AddIn#tips)
-  [AddInSimple](AddInSimple)

## Identifying COM objects

A COM object is identified by its ['ProgId'](https://msdn.microsoft.com/en-us/library/windows/desktop/dd542719(v=vs.85).aspx). There are a lot of possibilities to do it. A suggestion is to use 'Namespace.ClassName'. 

I explicitly specify the needed information like (see [AddInSimple.cs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/AddInSimple/AddinSimple.cs)):

    // Make sure Project Properties for Release has the Entry: 'Register for COM interop'
    // You may check registration with: https://community.sparxsystems.com/community-resources/772-ea-installation-inspector
    [ComVisible(true)]
    [ClassInterface(ClassInterfaceType.None)]
    [Guid("58E7B70F-16C4-4538-A4E8-AF4EAC27519B")]
    // ProgID is the same as the string to register for EA in 'Sparx Systems:EAAddins:AddInSimple:Default'
    // In description: 'Namespace.ClassName'
    // EA uses always the ProId.
    [ProgId("AddInSimple.AddInSimpleClass")]
    public sealed class AddInSimpleClass : EaAddInBase









## Register COM objects

You can register your COM objects by:

-  [WIX: Collect register information with WIX Heat](#register-with-wix-heat)
-  WIX: Register by yourself
-  During install, dynamic register the COM Cobjects

Each approach has its own pro and cons. I use the solution with WIX Heat because I hope that Heat will abstract me from changes and I haven't to care about details.

### Register with WIX Heat

Heat is a little program which makes a Component Entry for the WIX installation. It is part of [WIX Toolset](http://wixtoolset.org/).

Steps:

-  [Identify the DDLs to register](#com-objects-in-add-ins), I use one DLL for each COM Object
-  [Adapt the Heat collect batch file](#adapt-the-heat-collect-batch-file)
-  [Insert the Component entry in your WIX installation file](#insert-the-component-entry) (e.g files.wxs)
-  [Adapt Component entry](#adapt-component-entry)

#### Adapt the Heat collect batch file

I use the Heat [Collect.bat](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Collect/Collect.bat) to collect all COM object registration information. Each *.wxs file is the component definition to put in the [Files.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Files.wxs) file.

Remember: I put one COM object into one dll-file, one WIX '&lt;<Component>..&lt;/Component> definition for each COM-object.


#### Insert the Component entry

Insert the collected Component entry from heat (*.wxs file).
- From <Component>
- To </Component>

Add a comment before the component entry like, update your dll-name of course:

    <!--
      Update the following line with File Id=: 
      <File Id="filCA8A52E7876A339B3756985923353460" KeyPath="yes"  Name="hoToolsRoot.dll" Source="$(var.hoToolsRoot.TargetPath)" /> 
      by 
      Name="hoToolsRoot.dll" Source="$(var.hoToolsRoot.TargetPath)" />

      If you changed assembly version: '[assembly: AssemblyVersion("2.1.4")]' 
      Change all occurences of the version manually in this dll registration
    -->


#### Adapt Component Entry

Usually you maintain the Assembly Version of your DLLs in the properties of your VS Code. This looks like:

    // my DLL Assembly version, if COM Object don't forget to update version in registry of files.wxs
    '[assembly: AssemblyVersion("2.1.4")]' 

Because the Assembly version is part of the COM dll registration information you have to update the assembly version in the component definition of [Files.wxs](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/blob/master/Setup/Wxs/Files.wxs). 

![](images/NoAdminInstall3.png)

# Tips

## Check Installation

I use [EA Installation Inspector V4](https://community.sparxsystems.com/community-resources/772-ea-installation-inspector) to check the installation. It ships with a valuable description.

![Check installation with EA Installation Inspector V4](images/EaInstallationInspectorV2.png)

Visual Studio clean solution often helps!

![Check installation witn EA Installation Inspector V2, error](images/EaInstallationInspectorV2error.png)

In case of installation issues like can't load Add-In:

- If you change an assembly version ('[assembly: AssemblyVersion("2.1.4")]') of a dll with a COM object of your Add-In (Root + every Window) you have to update the [Component/File](#adapt-component-entry) information (collect by WIX or simply update the version in the Component definition)
- Use [EA Installation Inspector](https://community.sparxsystems.com/community-resources/772-ea-installation-inspector)

## Visual Studio

![](images/VsBuild.png)
![](images/VsAssembly.png)
![](images/VsDebug.png)


# References

-  [Add-Ins tips](AddIn#tips)
-  [Add-In simple](AddInSimple)
-  [Exploring EA, Non-admin installation of AddIns](https://exploringea.com/2016/05/26/non-admin-installation-of-addins/)
-  [Microsoft: Single Package Authoring](https://msdn.microsoft.com/en-gb/library/dd408068.aspx?f=255&MSPPError=-2147217396)
-  [WIX: GUI for per-user and per-machine installation](http://uvinw.com/per-machine-and-per-user-without-UAC-in-WiX/)
-  [Tutorial, Geert Bellekens: Addin in 10 Minutes](https://bellekens.com/2011/01/29/tutorial-create-your-first-c-enterprise-architect-addin-in-10-minutes/)
-  [EA Forum: Distributing Add-Ins with no admin privileges](http://www.sparxsystems.com/forums/smf/index.php?topic=30809.0)
-  [WIX](http://wixtoolset.org/)
-  [DLL registration by yourself](http://www.sparxsystems.com/forums/smf/index.php/topic,30809.msg241338.html#msg241338)
-  [DLL registration by code](http://www.sparxsystems.com/forums/smf/index.php/topic,30809.msg241183.html#msg241183)
-  [Microsoft Component Object Model, COM](https://msdn.microsoft.com/en-us/library/windows/desktop/ms694363(v=vs.85).aspx)
-  [Sparx Tricks and Traps](http://sparxsystems.com/enterprise_architect_user_guide/13.5/automation/tricksandtraps.html)


