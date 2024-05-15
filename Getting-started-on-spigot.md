##Maven

Add this to the repositories section in your ``pom.xml``:

```groovy
 <repository>
    <id>repsy</id>
    <name>PUT WHATEVER YOU WANT HERE</name>
    <url>https://repo.repsy.io/mvn/scaredrabbit/scaredsmods</url>
 </repository>
```

and add this to the dependencies section in your ``pom.xml``:
```groovy
 <dependency>
   <groupId>io.github.scaredsplugins</groupId>
   <artifactId>SubCommandLib</artifactId>
   <version>{VERSION}</version>
 </dependency>
```

Replace ``{VERSION}`` with the version you found on [Repsy](https://repsy.io/mvn/scaredrabbit/scaredsplugins/io/github/scaredsplugins/SubCommandLib/)
