# Download and Installation

Both Spring (using Thyemleaf) and JSP (using Apache Struts) versions are available as Maven projects.

The GoC Web Templates implement version **5.0.0/2.7.0** of the CDTS templates and WET v4.0.70.1.   
For more information: https://cenw-wscoe.github.io/sgdc-cdts/docs/index-en.html#Current_CDTS_supported_versions

## ESDC Environment/Network

Within the ESDC network, all versions of the template are available as Maven archetypes from SADE's Artifactory repository.

### System Requirements/Configuration

* **Java**: Java8+
* **Maven Configuration**: Maven must be configured properly on the developer's workstation to access SADE's Artifactory repository.
    * Information on how to configure Maven's **$HOME/.m2/settings.xml** and **Eclipse** can be found at: https://gccode.ssc-spc.gc.ca/snippets/297
    * SADE offers a guide on building/deploying Maven applications: http://architecture/sade-edap/WebCenter/Shared%20Documents/Doc/JADE/JADE%20Developer%20Guide.docx
* **Eclipse**: Neon+ (The project should work under any IDE supporting Maven integration or from the Maven CLI. The project is developed using Eclipse Oxygen)
* **WebLogic**: (JSP project) WebLogic 12c 12.2.1.3+ (The project no longer has a hard dependency on WebLogic and any JEE server/container can be attempted. The project was tested with WebLogic 12.1.3)

### Installation/Update

#### To create a new project from the corresponding Maven archetype, in Eclipse:
* Click ```File -> New -> Other...```
* Select ```Maven/Maven Project``` and click ```Next```
* Ensure ```Create a simple project``` is **NOT** checked and click ```Next```
* Click ```Add Archetype...``` and enter the following information before clicking ```OK```:
    * For Spring:
    >Archetype groupId=**ca.gc.gocwebtemplate**  
    >Archetype artifactId=**gocwebtemplate-sample-spring-archetype**  
    >Archetype version=**4.0.0**  
    * For JSP:
    >Archetype groupId=**ca.gc.gocwebtemplate**  
    >Archetype artifactId=**gocwebtemplate-sample-jsp-archetype**  
    >Archetype version=**4.0.0**  
* Ensure the newly added artifact is selected in the list and click ```Next```
* Enter the Maven groupId/artifactId/version for your new project and click ```Finish```
* A new project should be created in your Eclipse workspace, containing all sample pages. Depending on your version of Eclipse, web validation may have to be turned down (in particular Web Resources validation) if errors are showing up in provided HTML.   
* Explore the default configuration values under **src/main/resources** and more specifically the **cdn.properties** file in the **goc.webtemplate.global.config** package
* Explore the Sample Pages

#### To create a new project from the corresponding Maven archetype, from the command line:

For example:
```
mvn archetype:generate -DarchetypeGroupId=ca.gc.gocwebtemplate -DarchetypeArtifactId=gocwebtemplate-sample-spring-archetype -DarchetypeVersion=4.0.0
```

#### To update an existing project:
* To simply point your existing project to the new version of the WebTemplate library, update the corresponding property in your pom.xml to:
    ``` xml
    <webtemplate.version>4.0.0</webtemplate.version>
    ```
    **NOTE** that the web template version in the **cdn.properties** file should also be changed. Also, for the JSP project, the template/layout files and the static fallback HTML pages will need to be updated to the new version. For the Spring project, this only needs to be done if the layout and/or static fallback files were customized or the project is configured to point to an cutsom version of the CDTS.

* The sample project archive can be referred to for inspection and/or getting the new **cdn.properties** file and/or static fallback HTML pages. It can be downloaded from:
    > **Spring**: https://jade-repos.intra.dev/artifactory/libs-release/ca/gc/gocwebtemplate/gocwebtemplate-sample-spring/  
    > **JSP**: https://jade-repos.intra.dev/artifactory/libs-release/ca/gc/gocwebtemplate/gocwebtemplate-sample-jsp/  

## Other Departments

Departments external to ESDC do not have access to ESDC's Maven repository. The projects, downloadable from this page, have been setup with their own local Maven repository to hold the WebTemplate internal dependencies.

### System Requirements/Configuration

* **Java**: Java8+
* **Maven Configuration**: Maven must be configured properly on the developer's workstation (by editing/creating Maven's **$HOME/.m2/settings.xml**).
    * If a corporate repository is available, configuration should be setup to use it
    * If a corporate repository is not available, Maven will need access to the internet to get dependencies from Maven central.  If your environment is behind a proxy, it will have to be configured (https://maven.apache.org/guides/mini/guide-proxies.html).
* **Eclipse**: The project should work under any IDE supporting Maven integration or from the Maven CLI. The project is developed using Eclipse Oxygen.
* **WebLogic**: (JSP project) WebLogic 12c 12.2.1.3+ (The project no longer has a hard dependency on WebLogic and any JEE server/container can be attempted. The project was tested with WebLogic 12.1.3)

### Installation

* Download and extract any of the following packages:  

> **Spring** [gocwebtemplate-sample-spring-4.0.0.zip](https://github.com/wet-boew/cdts-JavaTemplates/files/13442206/gocwebtemplate-sample-spring-4.0.0.zip), 
[gocwebtemplate-sample-spring-2.7.0.zip](https://github.com/wet-boew/cdts-JavaTemplates/files/13442213/gocwebtemplate-sample-spring-2.7.0.zip)     
> **JSP** [gocwebtemplate-sample-jsp-4.0.0.zip](https://github.com/wet-boew/cdts-JavaTemplates/files/13442211/gocwebtemplate-sample-jsp-4.0.0.zip), 
[gocwebtemplate-sample-jsp-2.7.0.zip](https://github.com/wet-boew/cdts-JavaTemplates/files/13442215/gocwebtemplate-sample-jsp-2.7.0.zip)

#### To create a new project in Eclipse:
* Launch the Eclipse IDE
    * Click ```File -> Import...```
    * Select ```Maven/Existing Maven Projects``` and click ```Next```
    * On the Import Manven Projects dialog, click ```Browse```
        * Navigate to the extracted directory from the ZIP archive downloaded from the above link, (e.g. $HOME/projects/gocwebtemplate-sample-jsp) and click ```Select Folder```
        * Ensure the pom.xml file is selected in the list and click Finish
    * A new project should be created in your Eclipse workspace, containing all sample pages. Depending on your version of Eclipse, web validation may have to be turned down (in particular Web Resources validation) if errors are showing up in provided HTML.   
    * Explore the default configuration values under **src/main/resources** and more specifically the **cdn.properties** file in the **goc.webtemplate.global.config** package
    * Explore the Sample Pages

#### To update an existing project:
* To update an existing project to a newer version:
    * To point your existing project to the new version of the WebTemplate library, update the corresponding property in your pom.xml to:
    ``` xml
    <webtemplate.version>4.0.0</webtemplate.version>
    ```
    * For the new version to be visible to the project, the **local-maven-repo** directory, which contains the internal dependencies will also have to be merged or replaced with the newer one from the downloaded archive.
    * **NOTE** that the web template version in the **cdn.properties** file should also be changed. Also, for the JSP project, the template/layout files and the static fallback HTML pages will need to be updated to the new version. For the Spring project, this only needs to be done if the layout and/or static fallback files were customized or the project is configured to point to an cutsom version of the CDTS.

