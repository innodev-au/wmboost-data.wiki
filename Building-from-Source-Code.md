The project may be built with [Maven](http://maven.apache.org/).

All referenced dependencies are available in public Maven repositories. The only exception is the **wm-isclient.jar** file. To use it: 

* Grab the `wm-isclient.jar` file from your webMethods installation. It's normally under the `common/lib` folder at the base of your webMethods installation
* Copy it into the `lib/internalRepoOnly` folder in your project.

To build, run the following Maven goals: ``clean package``