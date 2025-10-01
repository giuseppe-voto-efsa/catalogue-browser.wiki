![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

## Migration to v1.2.13

This new version of ICT needs the settings page to be reconfigured

#### Updating
----
To correctly update ICT you need to press the "Reinstall ICT Tool" button inside the "Tools" menu.

<p align="center">
    <img src="images/ICT-Update-01.png" alt="Image" style="width: 400px"/>
</p>

#### Installing
----
If you need to install ICT from scratch you will automatically get the latest version.

## Configuring ICT Tool

Once the tool is updated press "Launch ICT" located inside the "Tools" menu of Catalogue Browser.

<p align="center">
    <img src="images/ICT-Update-02.png" alt="Image" style="width: 400px"/>
</p>

After the Excel window opens go to the ICT window and locate the "Settings" sheet, click on the name to open it

<p align="center">
    <img src="images/ICT-Update-03.png" alt="Image" style="width: 400px"/>
</p>

The page should open like this 

<p align="center">
    <img src="images/ICT-Update-04.png" alt="Image" style="width: 400px"/>
</p>

in the orange cell pointed by the green arrow a text should be inserted to make the tool work correctly.

### Internal EFSA Users

If you installed the Internal version of the Catalogue Browser (from Company Portal) then you should insert in the orange cell the following text
>  C:\Program Files\EFSA_Catalogue_Browser\data

### External Users

If you installed the External version of the Catalogue Browser then you should first locate the Catalogue Browser installer </br>
You can do so by following this steps.


  - Locate the Catalogue Browser shortcut on the desktop, Right-click it and select `Properties`
  <p>
    <img src="images/CB Right-Click-Marked.png" alt="Catalogue Browser Right-Click"/>
  </p>
  
  - Under the `Shortcut` tab,
  click the button
  `Open File Location`
  <p>
    <img src="images/CB Properties-Marked.png" alt="Catalogue Browser Properties"/>
  </p>
  
  - This will directly open the folder of your Catalogue Browser installation

The opened folder should look like this:
<p align="center">
    <img src="images/ICT-Update-05.png" alt="Image" style="width: 600px"/>
</p>

Then right click on the "data" folder and press "copy as path"

<p align="center">
    <img src="images/ICT-Update-06.png" alt="Image" style="width: 400px"/>
</p>

Then paste the path to the Excel orange cell (remember NOT to include any " symbol in the path)
> Example: C:\CB\data </br>

Close all Excel windows and launch ICT again, everything will be working correctly now.

