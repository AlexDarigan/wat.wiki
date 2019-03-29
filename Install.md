# Installing WAT

WAT does not currently exist Godot's Assert Library. The only way to install it is by downloading the WAT folder from here and placing it in your addons folder (create an addons folder if you don't already have one).

To enable WAT, go to Project -> Project Settings -> Plugins. Then switch WAT to active.

You will also need to create a folder called tests in your project's root directory

(In future versions, this will be done automatically and will be expanded on to handle subdirectories)

1) Clone the repo
2) Place the WAT folder from the downloaded repo into your project's addons folder*
3) Go to Project Settings -> Plugins
4) Set WAT Test Runner to active
5) Exit
6) You should now see "WAT Test Runner" beside the "AssetLib" button in your editor.

![placement](https://github.com/CodeDarigan/WAT/blob/master/screenshots/place.png))

*If you do not have an addons folder, extract the addons folder instead

# This is a link 
Next: Creating Tests