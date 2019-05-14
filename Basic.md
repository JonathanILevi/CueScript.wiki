A basic cue script looks like:

```
: ./soundFile.mp3
: ./secondSound.mp3
```

When this script file is loaded, pressing the "go" button will play the next line.

Every line starts with a colon and then a space, then the sound file.  The sound file starts with a "./" and then the name of the sound file (the extension is optional).  Make sure the sound files are in the same folder as the script.