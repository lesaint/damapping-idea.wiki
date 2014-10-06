# How to work on DAMapping IntelliJ IDEA plugin

current version of IDEA plugin (in branch master) is targeted at IDEA 12

**use IDEA community edition** to dev on the IDEA plugin

## set up IDEA

* follow instruction on IDEA's [Writing Plug-ins](http://www.jetbrains.org/display/IJOS/Writing+Plug-ins) page
    * you can skip creating a plugin module
* import the ```.iml``` file in directory ```ide-support/intellij-idea/integration-plugin```
    * ```.iml``` is currently configured for a SDK called ```IDEA IC-129.1359``` (default SDK name when importing IDEA 12.1.6)

## test the IDEA plugin

* open "Run/debug configuration" (```Build``` > ```Edit configurations...```)
* create a new "Plugin" configuration
* name it and use default values
* run/debug the configuration you created (it starts a new IDEA instance)
* make sure DAMapping plugin is enabled:
    * either open a project (such as one available in <https://github.com/lesaint/damapping-samples> or one of your own)
    * or go directly to plugin settings from IDEA Welcome screen (```Configure``` > ```Plugins```)
    * find DAMapping plugin and make sure it is checked
