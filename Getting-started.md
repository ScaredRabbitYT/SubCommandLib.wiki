## Maven

Add this to the repositories section in your ``pom.xml``:

```xml
 <repository>
    <id>repsy</id>
    <name>PUT WHATEVER YOU WANT HERE</name>
    <url>https://repo.repsy.io/mvn/scaredrabbit/scaredsmods</url>
 </repository>
```

and add this to the dependencies section in your ``pom.xml``:
```xml
 <dependency>
   <groupId>io.github.scaredsplugins</groupId>
   <artifactId>SubCommandLib</artifactId>
   <version>{VERSION}</version>
 </dependency>
```

Replace ``{VERSION}`` with the version you found on [Repsy](https://repsy.io/mvn/scaredrabbit/scaredsplugins/io/github/scaredsplugins/SubCommandLib/)

## Gradle

Add this to the top repositories section in your ``build.gradle``: 

```groovy
 maven {
   url "https://repo.repsy.io/mvn/scaredrabbit/scaredsplugins"
 }
```
and add this to the dependencies section in your ``build.gradle``:
```groovy

implementation "io.github.scaredsplugins:SubCommandLib:${project.subcommandlib_version}"

```

You should put ``subcommandlib_version`` in your ``gradle.properties`` as:

```groovy

subcommandlib_version = {VERSION}

```
Replace ``{VERSION}`` with the version you found on [Repsy](https://repsy.io/mvn/scaredrabbit/scaredsplugins/io/github/scaredsplugins/SubCommandLib/)

**_Note that doing ${project.subcommandlib_version} after ``SubCommandLib:`` and all steps afterwards are not neccessary as you can also put the version direct after ``SubCommandLib:``_**

## Now further

See [Adding subcommands](https://github.com/ScaredRabbitYT/SubCommandLib/wiki/Adding-Subcommands) to add subcommands