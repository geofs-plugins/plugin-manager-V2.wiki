# Getting Started #
This page will help you create your own plugin. All of Sky'x plugins have to be hosted at github and as a result, open source.

## Setting up your repo ##
First create a github account and a github repo (it has to be public). After that create a branch and call it ```release```, make sure the spelling is exactly the same and all lower case.  
The release branch is where all of your plugin's source code and setting files should be.  
You can as many branches you want, but remember that if it's not on ```release``` it does not count.

## Creating a config file ##
After your created your ```release``` branch, you need to create a settings file that will contain all of your plugin's metadata.  
Create a file and call it ```settings.json``` and fill it in according to the following template :
```
{
     "name" : "<plugin_name>",
     "author" : "<your_name_or_alias>",
     "version" : "<plugin_version>",
     "description" : "<plugin_description>"
}
```

## Source Code ##
Create a file called ```main.js```, this file is the file that will be executed. In this file you are free to use the SkyX api.  
You might also want to use several source files in your plugin, to keep it organized, you can do that by adding a ```source``` parameter and pass it a list of strings, who represent the names of your source files.  
All of those source files have to be at the same directory as the settings file. The source files will be loaded according to the order of the list.

## Advanced settings ##
If your file depends on some other SkyX plugins, you can add a ```dependencies``` parameter to your settings file. Then specify a list of SkyX plugins that you wish to use in your plugin and we will take care of the rest 😄 .  
