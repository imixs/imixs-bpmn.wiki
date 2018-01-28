All releases of components and applications from this project are build with the configuration and build framework Maven using the tycho-maven-plugin.

During development we work with snapshot staging concept from maven like in the Imixs Workflow main project. A new release is created manually because several settings need to be changed for a new release, so the maven release command can not be used here.

## Create a new release
To create a new release follow these steps:

1. Switch into the master branch
2. Verify that your current development sources are up to date
3. Run tests on the master branch. Run all the tests. If one or more fail, fix them first.
4. Create a Tag Version from the latest version using the git tag command 
5. Update the feature version number in the feature.xml to the next release number
6. Update the Bundle-Version in the MANIFEST.MF of the plugin module to the next releasenumber
7. Update the pom version number for the parent pom and all module poms. 


## Updatesite
To generate the artifacts for the eclipse update site call:

    mvn clean install

During the Maven build process the artifacts for the Eclipse Update site are generated automatically. The artifacts are located in the target folder /repository/ in the maven module org.imixs.exlipse.bpmn2.updatesite.

