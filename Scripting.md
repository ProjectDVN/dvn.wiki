In the folder data/game/scripts add your .vns files (short for Visual Novel Script)

The file structure of a .vns file is simply an expanded upon INI file.

You may add folders to keep your files structured etc.

*main* is by default the main script executed when a new game is started.

## Example

```ini
[main]
music=Act
background=MainMenuBackground
act:1:Start Story=Introduction

[1]
background=Train_Day
music=Relax2
text:2=...

[2]
charName=Ryo
text:3=... What a journey... What even happened?

[3]
charName=Ryo
text:4=... Mom passed... Dad wants me to move back in with him...

[4]
charName=Ryo
text:5=... I'm confused... I feel alone...

[5]
charName=Ryo
text:school=... Tomorrow is a new day, back in my old school. I wonder how everything will be then...
```

## Properties

Properties that must be present every time are:

* text, option or act.

*background=VALUE* where *VALUE* is the name given for a background entry within the resource file data/game/backgrounds.json

*music=VALUE* where *VALUE* is the name given for a music entry within the resource file data/game/music.json

*sound=VLAUE* where *VALUE* is the name given for a sound effect entry within the resource file data/game/music.json

*char=VALUE* where *VALUE* is the name given for a character entry within the resource file data/game/characters.json - Creates a new character entry within the scene.

*charName=VALUE* where *VALUE* is the name of the character speaking.

*charNamePos=VALUE* where *VALUE* is a given value for the position of the name. Values supported are *left*, *center* and *right*

*charColor=VALUE* where *VALUE* is a given hex code ex. fff for white; this sets the character name color.

*charPos=VALUE* where *VALUE* is a given value for the position of the character. Values supported are *topLeft*, *topCenter*, *topRight*, *left*, *center*, *right*, *bottomLeft*, *bottomCenter*, *bottomRight*

*text:SCENE=VALUE* where *SCENE* is the next scene entry and *VALUE* is the text to display. If *SCENE* is *end* then the story ends and the player will be returned to the main menu.

*animation:X,Y* where *X* and *Y* are given x and y coordinates for the animation to be displayed. Remember to add the animation to the resource file data/game/animations.json

*animation:X,Y:REPEAT* where *REPEAT* is a boolean value of whether the animation repeats until next scene. Values supported are *true* and *false*.

*animation:X,Y:REPEAT:POSITION* where *POSITION* is a given position for the animation. Values supported are *topLeft*, *topCenter*, *topRight*, *left*, *center*, *right*, *bottomLeft*, *bottomCenter*, *bottomRight*

*image:X,Y* where *X* and *Y* are given x and y coordinates for the image to be displayed. Remember to add the image to the resource file data/resources/main.json

*image:X,Y:POSITION* where *POSITION* is a given position for the image. Values supported are *topLeft*, *topCenter*, *topRight*, *left*, *center*, *right*, *bottomLeft*, *bottomCenter*, *bottomRight*

*option:SCENE=VALUE* where *SCENE* is the next scene entry when the option is chosen and *VALUE* is the text to display for the option.

*act:SCENE:CONTINUE_TEXT=VALUE* where *SCENE* is the next scene entry, *CONTINUE_TEXT* is the text of the continue label, *VALUE* is the text of the act view.