In order to use BMusic inside Blender's Python, we need to do some setup.

Create a folder for storing Python libraries for use in Blender. Make this folder structure:

```
blender_scripts   # set in preferences
|_ modules
   |_ bmusic
      |_ ...
```

You can download bmusic scripts from the latest release on GitHub:
https://github.com/phuang1024/bmusic/releases/latest

In Blender, set the scripts directory by going to Preferences > File Paths > Scripts.
Point it to the folder marked "set in preferences" above, and save preferences.

To test it, run `import bmusic` in Blender Python.