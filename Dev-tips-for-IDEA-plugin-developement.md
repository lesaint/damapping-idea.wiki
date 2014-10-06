# Dev tips for DAMapping IntelliJ IDEA plugin

## clean live tests

To make sure your project starts clean and that any modification you made to the plugin is applied, clear the caches before shutting down the test instance of IDEA :

* go to ```File``` > ```Invidate Caches...``` and select ```Invalidate``` then quit IDEA
* you can also choose ```Invalidate and restart``` which will do the same as IDEA can not restart a test instance, it will only stop the instance
