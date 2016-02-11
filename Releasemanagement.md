All releases of components and applications from this project are build with the configuration and build framework Maven using the tycho-maven-plugin.

During development we work with snapshot staging concept from maven like in the Imixs Workflow main project. There for we use the mvn release command to release a new version.

    mvn release:prepare 

The current development release is located in the master branch. If a version is stable or used in a productive environment we create a release from the latest development version. A new release will be tagged in the code repository. For details about the maven release process see imixs releasmanagement

**Note:**
A new release may not contain any snapshot dependencies from imixs-workflow components!
Patches of an already release version are managed in a release branch with the major and minor version number. 

##Create a new release
To create a new release follow these steps:

1. Switch into the master branch
2. Verify that your current development sources are up to date
3. Run tests on the master branch. Run all the tests. If one or more fail, fix them first.
4. Update the feature version number in the feature.xml to the next release number
5. Update the Bundle-Version in the MANIFEST.MF of the plugin module to the next releasenumber
6. Release the current snaptshot release (see below)

maven command: 

    mvn clean
    mvn release:prepare

Finally remove the maven release prepare and backup pom files and push the udpated pom.xml to GitHub


##Updatesite
To generate the artifacts for the eclipse update site call:

    mvn clean install

During the Maven build process the artifacts for the Eclipse Update site are generated automatically. The artifacts are located in the target folder /repository/ in the maven module org.imixs.exlipse.bpmn2.updatesite.

