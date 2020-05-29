In this section you find information how to commit to the [Eclipse BPMN2](https://www.eclipse.org/bpmn2-modeler/) project and how the build and release process is organized. For general information about the concepts of the Eclipse BPMN2 plugin extension mechanism see the [BPMN2-Modeler/DeveloperTutorials](https://wiki.eclipse.org/BPMN2-Modeler/DeveloperTutorials).

# Source Code

The source code of the Eclipse BPMN2 plugin is organized in several projects:

## Eclipse BPEL Designer

https://projects.eclipse.org/projects/soa.bpel

    git clone git://git.eclipse.org/gitroot/bpel/org.eclipse.bpel.git

This is currently released in version 1.1.2.Final-v20180621-1835. In your master branch we have 1.1.3 (which some minor changes from your side). So we should release this version

## Eclipse Business Process Model and Notation (BPMN2)

https://projects.eclipse.org/projects/modeling.mdt.bpmn2

    git clone git://git.eclipse.org/gitroot/bpmn2/org.eclipse.bpmn2.git

This project is release in version 1.5.0.Final-v20180515-1526

## Eclipse BPMN2 Modeler Project

https://projects.eclipse.org/projects/soa.bpmn2-modeler

    git clone git://git.eclipse.org/gitroot/bpmn2-modeler/org.eclipse.bpmn2-modeler.git

This project is released in version 1.5.2

 
## The Eclipse BPMN2 Web Site

The project web site is also hosted on git. 

https://git.eclipse.org/c/www.eclipse.org/bpmn2-modeler.git/

    git clone ssh://rsoika@git.eclipse.org:29418/www.eclipse.org/bpmn2-modeler

Further information about the website management can be found [here](https://www.eclipse.org/projects/handbook/#resources-website)

Changes can be committed directly into the master branch via gerrit. You need to review,verify and submit your changes in gerrit after a commit. See also the commit section below.



# How to Commit

To commit an new change follow these steps:

### 1.) Create a new Bugreport

First create a new Bugzilla Issue describing the change.

https://bugs.eclipse.org/bugs/enter_bug.cgi?product=BPMN2Modeler

### 2.) Commit your Changes 

Now you can commit your changes via Gerirt. For this it is important to create a valid commit message in the following format

    Bug 536236 - my message....
    
    details.....
    
    Change-Id: I000000000000000000000000000000000000000000
    Signed-off-by: Ralph Soika <ralph.soika@imixs.com>

### 3.) Verifiy Changes via Gerrit

Changes are not directyl visibile. First the commit is pushed into Gerrit. This is a kind of 'Team-Review-Platform'. After a new commit you will see a gerrit link. Copy this link and open it in your web browser. You can now do a Code-Review and submit the change. This process is simmilar to a Pull-Request auf Github.

With the following Gerrit URL you can verify open commits:

https://git.eclipse.org/r/#/q/status:open+project:bpmn2-modeler/org.eclipse.bpmn2-modeler+branch:master

For the submit in Gerrit you need to perform 3 steps (you have to be loged in!):

 * review your code
 * verify your code 
 * submit your code

After the submit in gerrit you can pull again your changes locally from gerrit. This is an important step before you continue local bug fixing!

You will also find a description about this procedure in the [BPMN2 Developer Wiki](https://wiki.eclipse.org/BPMN2-Modeler/DeveloperTutorials/HowToStartContributing)

## The Git Repo

With the following URL you can check the official master branch code:

https://git.eclipse.org/c/bpmn2-modeler/org.eclipse.bpmn2-modeler.git/


## Test your Local Build

For local testing you can build with using the corresponding profile:

    $ mvn clean install -Pplatform-2019-06 -Dcbi.jarsigner.skip=true


# Nightly Builds

Each commit made via gerrit triggers a nighly build job in Jenkins.
You can monitor these builds processes here:

https://ci.eclipse.org/bpmn2/job/bpmn2-modeler.nightly/

The Jenkins Server uses a special userID to write the build results named 'bpmn2'. This user needs sufficient write access.

 
## Publish a Nigthly Build

When the nightly build job completes go ahead and run the publish job via jenkins:

https://ci.eclipse.org/bpmn2/job/bpmn2-modeler-publish/

Also this job should have the correct params. The results form a nightliy build can be verified here:

https://download.eclipse.org/bpmn2-modeler/updates/
 
## Jenkins Support

In case of any problem you can open an issue in Bugzilla group 'Community' under the component 'CI-Jenkins'

Example: https://bugs.eclipse.org/bugs/show_bug.cgi?id=563584



# How to update the pom version

Bumping the version number of bpmn2 modeler you can use a script. 

1. First create an issiue in bugzilla
2. Next you can use the script changeVersion.sh

Specify the old and the new version like this:

    changeVersion.sh <oldVersionString> <newVersionString>"

Example:

    $ cd git/org.eclipse.bpmn2-modeler
    $ ./scripts/changeVersion.sh 1.5.1-SNAPSHOT 1.5.2-SNAPSHOT

Finally commit your changes


# Adding a new Platform Release

To add a new platform release the parent/pom.xml file must be extended with a new profile entry like this

           <profile>
			<id>platform-2019-06</id>
			<activation>
				<property>
					<name>platform-version-name</name>
					<value>2019-06</value>
				</property>
			</activation>
			<properties>
				<eclipse-site>http://download.eclipse.org/releases/2019-06</eclipse-site>
				<platform-version>[4.8,5.2)</platform-version>
				<platform-version-name>2019-06</platform-version-name>
				<eclipse.orbit.url>https://download.eclipse.org/tools/orbit/S-builds/S20200128200239/repository</eclipse.orbit.url>
			</properties>
			<build>
				<plugins>
					<plugin>
					    <groupId>org.eclipse.tycho</groupId>
					    <artifactId>tycho-surefire-plugin</artifactId>
					    <version>${tycho-version}</version>
						<configuration>
							<useUIThread>false</useUIThread>
						</configuration>
					</plugin>
				</plugins>
			</build>
		</profile>


In addition the graphiti repo need to updated 

                 <repository>
			<id>eclipse-graphiti</id>
			<url>http://download.eclipse.org/graphiti/updates/milestones/S-0.17.0M3-202005151449/</url>
			<layout>p2</layout>
			<snapshots>
				<enabled>true</enabled>
			</snapshots>
			<releases>
				<enabled>true</enabled>
			</releases>
		</repository>

The profilename must match the official platform name form Eclipse. 
you can find infos here

https://download.eclipse.org/releases/2019-06/
https://download.eclipse.org/tools/orbit/S-builds/
https://download.eclipse.org/graphiti/updates/milestones/





# The Official Build Process

The official build process  build 
