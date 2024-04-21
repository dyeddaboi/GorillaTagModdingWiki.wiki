# Modding Template
Graicc's Modding Template is a great way to get started with mod making, though it is not recommended for those who are more experienced. You can find a tutorial on how to use it [here](https://github.com/Graicc/GorillaTagModTemplate).
### Before you start with the modding template there are a few things you need to change.
First of all, open the .csproj file, we need to change the DotNet version we are using.
***
![](https://github.com/dyeddaboi/GorillaTagModdingWiki/blob/main/WikiAssets/ModdingTemplate/TemplateCsProj.png?raw=true)
***
Then double click on the highlighted part of the solution hierarchy above.
This will have the same name as your mod.
***
This next part is only needed for Oculus or Linux users who didn't configure the path in the command line. If your not one of those two people, Congratulations! You can start coding in the Plugin.cs file. Note: the built mod will automatically be put into the plugins folder.
***
![](https://github.com/dyeddaboi/GorillaTagModdingWiki/blob/main/WikiAssets/ModdingTemplate/TemplateOculusProps.png?raw=true)
***
Open the .props file as shown above.
***
![](https://github.com/dyeddaboi/GorillaTagModdingWiki/blob/main/WikiAssets/ModdingTemplate/TemplateOculusChangePath.png?raw=true)
***
Then change the above path to your gorilla tag directory, by default for oculus users this should be "C:\Program Files\Oculus\Software\Software\another-axiom-gorilla-tag", for linux it should be "~/.steam/steam/steamapps/common/Gorilla Tag".