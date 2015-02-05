# How to work on DAMapping IntelliJ IDEA plugin

**use IDEA community edition** to dev on the IDEA plugin

## branches

* master:
    * targets IDEA 12
    * supports the DAMapping framework 0.4.0
    * unreleased beta initial implementation of the integration plugin
* 139: 
    * targets IDEA 14
    * branch currently under development
    * supports for the DAMapping framework 0.6.0 under development

## set up IDEA

* follow instruction on IDEA's [Writing Plug-ins](http://www.jetbrains.org/display/IJOS/Writing+Plug-ins) page
    * regarding creating a SDK, my advice is the following:
        - create a clone of the GitHub repo (jetbrain's repo is mush slower)
        - in that clone, checkout a branch (eg. branch 139 for IDEA 14)
        - copy the clone to a new directory (eg. `cp -r idea_clone idea_14_branch_139`)
        - delete the `.git` repository from this directory `rm -Rf idea_14_branch_139/.git` (will save a lot of disk space)
        - you can now reference the `idea_14_branch_139` directory when creating a SDK in IDEA
        - you can repeat the procedure when developing against multiple versions of IDEA
        - to update the `idea_14_branch_139` directory, close IDEA, delete the directory, update the Git clone and recreate the directory with the same name, restart IDEA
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
