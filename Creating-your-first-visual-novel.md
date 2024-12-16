# Creating your first visual novel

To create your first visual novel with Project DVN simply follow this guide.

## Requirements

* Download a D compiler such as DMD from here: https://dlang.org/download.html
* Download dub (if not installed with the D compiler) here: https://github.com/dlang/dub/releases
* Download the empty visual novel project here: https://github.com/ProjectDVN/Empty/archive/refs/heads/main.zip

You may skip downloading the D compiler and dub if you don't wish to modify any code and only wish to script your visual novel.

## Change titles

* Open build/client/data/settings.json
* Change "title" and "loadTitle" to whatever you desire.

## Change save data

* Open build/client/data/settings.json
* Change "saveBackground" and "saveMusic" to match the resources given for your first scene.

**Note: This can be done when you have added backgrounds and music. It doesn't have to be done now.**