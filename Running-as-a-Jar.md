You will probably want to keep a CodeJohnny Project open while customizing your templates and adding new templates. In this section we will cover how to use CodeJohnny as an Executable Jar and maintaining a centralized Template library.

## Using a Centralized Template Library

By default templates are located in the project root `/templates` folder and configuration files in `/resources`. To Run as a Jar you will need to configure both *TEMPLATES* and *CONFIG* external folders. Set the root path to those external directories in your `codejohnny.properties` *codejohnny.directory* property. In the example the entry would look like this:

`codejohnny.directory=/home/daveburke/codejohnny/`

where the contents of the `codejohnny` folders would look like this:

```bash
/home/daveburke/codejohnny/config
    - connections.xml
    - globalproperties.xml
/home/daveburke/codejohnny/templates/
    - templates from project root /templates 
```

Since you may want to go back to your CodeJohnny Project to create new templates and classes it is best to perform the following steps:

1. Create a directory for your External CodeJohnny Files. Example: `~/codejohnny`
2. Create softlinks to your project `/resources` (as `/config`) and `/templates` directories from `~/codejohnny`.

```bash
$ ln -s /ubuntuland/projects/codejohnny/src/main/resources /home/daveburke/codejohnny/config
$ ln -s /ubuntuland/projects/codejohnny/templates /home/daveburke/codejohnny/templates
```

Your external CodeJohnny Directory should look like the following:

```bash
daveburke@idaho ~/codejohnny $ 
lrwxrwxr-x  config -> /ubuntuland/projects/codejohnny/src/main/resources
lrwxrwxr-x  templates -> /ubuntuland/projects/codejohnny/templates
```

## Building CodeJohnny

CodeJohnny is built with Gradle, so simply build as usual with `$ gradle clean build` to get started, or build CodeJohnny in your IDE.

To create an Executable Jar use the`fatJar` Gradle task, or `$ gradle clean build fatJar.`

*Continue on to [Licensing and Support](Licensing-and-Support)