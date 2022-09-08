There are many different ways of setting up an infrastructure that supports DataSHIELD. This comes about for several reasons:

* Institutions have their own technical policies and arrangements which influence and constrain what is possible
* Consortia have different approaches to addressing technical considerations

In this section we will look at some of the technical considerations and the options that are available for infrastructures supporting DataSHIELD.

## Operating systems and containerisation

Windows is not generally supported by any of the platforms that can provide DataSHIELD functionality. Ubuntu or Redhat Linux are preferred. In the past, the different software components that are needed to run DataSHIELD had to be installed onto a server or virtual machine. For example, a database is needed to hold the data, so this would need to be installed, and then configured to work as required. Other libraries such as Java might need to be installed. This made it complex because there was scope for different versions of software and how they are set up. These variations could either be left for each group to resolve as best they can, or by providing very detailed documentation. This requires instructions like:

> Using apt, you can install Java 8 via the following sequence of commands:
> ```
> sudo add-apt-repository ppa:webupd8team/java
> sudo apt-get update
> sudo apt-get install oracle-java8-installer
> ```

To maintain takes a lot of effort and still leaves scope for errors in interpreting the many pages of instructions.

An attempt to address this has been made through the use of *containerisation* technologies such as Docker and Kubernetes. These provide advantages although not all institutions are willing to use them. This reluctance can be due to a caution around adopting new ways of doing things or a lack or local expertise. 

Containers allow a developer to package up an application with all of the parts it needs, such as libraries and other dependencies, and ship it all out as one package. Furthermore, the interaction and configuration between all the containers needed to run DataSHIELD can be specified in a machine readable file. As long as the host server is running a container platform like Docker or Kubernetes, they can reproduce a standard configuration.


Not using Docker makes it more challenging to have a working set up, and it can be harder to upgrade the R components.

### What about ready made Virtual Machines?

Providing a ready configured Virtual Machine is a more heavy weight approach (they can be large to move around) and does not help with upgrades. Either the maintainer has to upgrade the software from the command line (leaving scope for errors) or the whole VM needs to be replaced. Replacing the VM would require data and configurations to be ported across.

## Location of infrastructure

There are options about where the hardware that hosts the stack supporting DataSHIELD is situated. The options are to use:

* Local infrastructure, either within the department or at an institutional level, managed locally
* Local infrastructure but managed by a 3rd party
* Infrastructure at another (partner) institution either managed locally or by the hosting institution
* 3rd party infrastructure (e.g. AWS) either managed locally or by the hosting institution

To help choose an option, the following things 

* Control of data
* Skills and time required locally


Generic VM infrastructure where there is more freedom, or if the server has to remain within the secure environment?

From https://docs.google.com/presentation/d/1mgf14W4Eo7OMIUvf21EowaI4OQ7o-G4b/edit#slide=id.ga5255e953b_1_7 Also hosting on behalf of others:
![image](https://user-images.githubusercontent.com/8521654/185689813-a7febe47-4d49-4cde-858a-9d43b5ac0df3.png)
![image](https://user-images.githubusercontent.com/8521654/185696786-1aac2bb8-e1fa-439b-8b6b-fe08e7a804cc.png)


## Networking

Networking - will they open the firewall to all or only a specific range? This will influence if you need a central analysis server or not.
Do they have the ability to assign a fully qualified domain name to their server and obtain an SSL certificate? This can be challenging for some institutions which means they end up using a self signed certificate (this is possibly OK if the firewall is not open to all).

## Authentication

Authentication - lots of options. 2FA. Centralised and so on.

Passwords, access tokens, how not to upload to github

## Analysis server

Central analysis server. pros and cons.

## Back up and restore

no particular suggested solution

## Scaling, load balancing

What data and what are you doing to it? See "resources"

# Opal
The work on Opal has been led by Epigeny. An overview of Opal can be found here: https://opaldoc.obiba.org/en/latest/index.html

Current implementation

Opal is now integrated with the Rock R server which is a modern implementation of a R server with a REST API, built-in security, configurable user session management and the capability of scaling horizontally: Opal can connect with multiple R servers, grouped in a cluster. This allows to balance the load of the analysis between multiple computation nodes.
Opal also supports multiple clusters of Rock R servers. This allows different R environments: different R versions and different R packages installed. This paradigm is known as Profiles and solves a challenge around users having different DataSHIELD package requirements and 

# Coral

Coral provides Opal to host DataSHIELD and other OBiBa applications (for cataloguing) in a ready configured arrangement of Docker containers. This reduces the need for data owners to have detailed knowledge about Docker.


# Armadillo

Armadillo (led by UMCG):

Current implementation

While the pieces were in place for Armadillo during Period 1, during the second period the functionality of Armadillo has undergone considerable improvement:

Delegated authentication can be provided via [ELIXIR](https://elixir-europe.org/services/compute/aai) to allow users to have a single sign on for all nodes
Architectural changes to allow the usage of profiles as described for Opal. This includes the provision of a central analysis server that is compatible with profiles ([JupyterHub](https://github.com/molgenis/molgenis-ops-helm/tree/master/charts/jupyterhub))
Development of data upload tools to check data sets against a defined data model and check each variable for quality and consistency ([dsUpload](https://lifecycle-project.github.io/ds-upload))
Provide a variety of installation options: on a VM ([with Ansible](https://galaxy.ansible.com/molgenis/armadillo)) or Kubernetes cluster ([via Helm chart)](https://github.com/molgenis/molgenis-ops-helm/tree/master/charts/molgenis-armadillo)
We implemented profiles within Armadillo in version 2.0 (https://github.com/molgenis/molgenis-service-armadillo/releases/tag/armadillo-service-2.0.0). This allows users to use different RServer deployments both with Kubernetes and VM-based deployments.
