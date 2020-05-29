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


 