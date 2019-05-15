Cue Scripts are super easy; even someone who has never looked at a line of code before can easily do basic scripts.

# Installing
First let us get Cue Script installed.

## Windows

### Install Cue Script
TODO

### Editor
Windows has Notepad a simple text editor that is simple and does just what you need for Cue Scripts.
Some more advanced users may like to use something like Notepad++.

# Setup a Show
Create of folder for your show somewhere on your computer.  Place all your sound files in this folder.

TODO: Make sure this is accurate; In Windows:  An easy way to do this is to right-click on you desktop and select New>Folder and enter some name (the name of your show is advised).
If you double click on this folder it will open up, you can now drag and drop all you sound files into this folder.

# Making Scripts
In your show folder (the one we created above) create a text file with the ".cues" extension and edit it with notepad.

TODO: Make sure this is accurate; In Windows:  As above double click on the folder to open it.  Right-click in the center of the opened folder and select New>Text File give it a name, be sure the extension is ".cues".
TODO: More help making script file;

## Basic Script
Your script file lists how your show cues are ordered and when to play.  The basic functionality of Cue Script is to simply play the next sound effect when the go button is pressed.  Cue Scripts can get far more featureful and you will gradually learn more.

A basic Cue Scripts is just a list of the sounds in your show in the order to play them.
In you Cue Script file start every line with a colon and then a space (": "); more spaces is always fine but at least one space is necessary.  Then put the name of your sound "DoorBell" (on Window case does not mater "doorbell" will work too).  If your sound file ends with ".mp3" or ".wav" or other "." something you can skip it.  (Technically every file will have an extension though on Windows it is by default hidden.)

Here is an example:
```
: doorbell
: Knocking
: doorbell
: DoorBell
```

When you launch Cue Script and load your script, it will wait for you to press go.
After you press go it will play the first sound (doorbell in the example) and then wait for you to press go again.
After you press go again it will play the second sound (knocking in the example) and then it will wait for you to press go again.
And so forth.