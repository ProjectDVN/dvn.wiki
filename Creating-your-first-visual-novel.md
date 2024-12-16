# Creating your first visual novel (WIP)

To create your first visual novel with Project DVN simply follow this guide.

## Requirements

* Download a D compiler such as DMD from here: https://dlang.org/download.html
* Download dub (if not installed with the D compiler) here: https://github.com/dlang/dub/releases
* Download the empty visual novel project here: https://github.com/ProjectDVN/Empty/archive/refs/heads/main.zip

You may skip downloading the D compiler and dub if you don't wish to modify any code and only wish to script your visual novel.

### Building and running

For Windows you can simply run the **build.bat** script which will automatically build the project for you.

For other platforms such as Linux/macOS please compile using ex. `dub build -a=x86_64` on the correct folder.

You may inspect build.bat and copy the behavior manually.

**Note: This step is only required if you downloaded a d compiler, dub and wish to modify any code.**

For events you can use in your code etc. please see: https://github.com/ProjectDVN/dvn?tab=readme-ov-file#events

## 1. Change titles

* Open build/client/data/settings.json
* Change "title" and "loadTitle" to whatever you desire.

## 2. Change save data

* Open build/client/data/settings.json
* Change "saveBackground" and "saveMusic" to match the resources given for your first scene.

**Note: This can be done when you have added backgrounds and music. It doesn't have to be done now.**