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

## Physical location of infrastructure

There are options about where the hardware that hosts the stack supporting DataSHIELD is situated. In this section we will try to explain the options that are available:

* Local infrastructure, either within the department or at an institutional level, managed locally
* Local infrastructure but managed by a 3rd party (could be another consortium partner or independent)
* Infrastructure at 3rd party, managed by the 3rd party (could be another consortium partner or independent)

Note that within these broad definitions there is scope for variation. For example, the local institution might decide to use AWS infrastructure which has benefits around costs and flexibility of capacity. This would have to be in line with the data's policy as it strictly is leaving the institution.

The pros and cons of these methods are summarised below:

  | Local | Local but managed remotely by an external IT support team | Completely remote, hosted by a third party
-- | -- | -- | --
**Control over own data** | 100%, protected by physical location | 100%, protected by contract* required with the external party for data handling | 100%, requires a contract* for data handling and extensive security requirements for data storage and more trust!
**Involvement of own IT department and accompanying skills and time required** | 100%. All problems have to be solved locally. | 50-50. Local IT dept required for set-up but day-to-day management is outsourced to a third party. Need secure way for third party to access the system (e.g. VPN) | ~0% After initial involvement of local IT/legal department for determining the security aspects of the contract*
**Capacity requirements in the IT infrastructure, eg for omics data** | 100%. All capacity requirements have to be met locally. | All capacity requirements still have to be met locally. | All capacity requirements are handled by the third party (and should be included in a contract)
**Data transfer involved?** | No | No – but contract* required for data handling | Yes, with accompanying contracts*
**How payments work** | Pay your IT department  yourself | Easier to pay an external party with grant applications? | Easier to pay an external party with grant applications?

\* One of the advantages of the DataSHIELD approach is to reduce the need for data transfer/handling agreements, as these often take a long time to prepare. Although in these scenarios they are required, they are only needed between the institution providing the data and the institution providing the infrastructure. Once it is in place, any new group wanting to use the data via DataSHIELD will not need such an agreement and therefore overall the need for these agreements is significantly reduced.

## Networking

In this section we discuss the decisions that need to made around networking issues that consortia might encounter.

### Central analysis server

Previously we described the "client side" as being a computer local to the analyst, where they write code that gets sent to the "server side" which are the computers where the data are held. The "client side" computer could be the analyst's own personal computer with the appropriate DataSHIELD R packages installed, but many consortia choose to provide analysts with a log on to a "client side" computer that is available to all consortium analysts - frequently referred to as the "central analysis server".

There are two main reasons for doing this. Firstly, the analyst doesn't have to set up their own computer to run the client side DataSHIELD packages. The second reason relates to the fact that the "server side" computer hosting the data has to accept inbound connections from the "client side" computer requesting the analysis. If every user has their own personal "client side" computer, the data owner either has to manage a list of IP addresses to permit through the firewall (this will be difficult to maintain, as someone's IP address might change if they decide they want to work in Starbucks) or open the firewall to inbound connections from the internet (bad people will try and get in). Some institutions, particularly if they are a hospital or located within a hospital, do not like open their firewalls to inbound connections from the internet as this presents a security risk. Having a single, well maintained and protected "client side" computer for all users that connects to the server holding their data is more attractive as the firewall can be opened to a single IP address and the security risk is much reduced.

That said, it means that someone has to provide and maintain the central analysis server, which might not be possible long term. And some institutions may be confident in their security measures to open up to the internet anyway, for example if they have a Universal Threat Management (UTM) system and an additional perimeter firewall.

![image](https://user-images.githubusercontent.com/8521654/189704754-ea00b76b-5f6a-469f-bf26-23b0bcca5a42.png)

### SSL certificates

When you connect securely to a website, the connection is encrypted using the site's SSL certificate. The certificate also verifies the site's identity. Without it, an intruder could place their computer between you and the website and pretend to be the website in order to steal your credentials. Therefore servers hosting DataSHIELD should also use an SSL certificate. This illustrates a scenario where a group looking to set up a server will need to liaise with their institutional level IT team, because using an SSL certificate requires you to have a correctly registered web address. This means your server must be found at something like "datashield.myuni.ac.uk" (a "fully qualified domain name") rather than an IP address like "187.234.123.11". Registering the web address will need the input of an institution level IT team. Additionally there may be a cost associated with the certificate. 

It is worth noting that Coral allows a certificate to be generated automatically and for free using the **Let's Encrypt** service. The server will still need to be registered at a proper web address rather than an IP address, which may need work from institutional IT teams.

## Authentication

Traditionally a username and password have been used to allow a user to authenticate themselves for each system they access. More recent models aim to simplify this for the user and improve security for system owners. The downside of this is that these arrangements can be more challenging to understand and implement. In this section we explore some of the authentication options.

### Central authentication
In large consortia, a user could potentially end up with a lot of different usernames and passwords for each data source they wish to work with. This can be difficult to manage. Therefore it could be desirable to make use of a central authentication service. For Opal, another application called [Agate](https://agatedoc.obiba.org/en/latest/) is available that can provide this central authentication. 

![image](https://user-images.githubusercontent.com/8521654/193076838-22aa727d-6e17-46d7-aff9-cb1e2894fdba.png)

**TO DO** point of confusion around Agate providing OAuth2/OpenID connect flow and Opal saying it can use Keycloak

In Opal, if an external identity provider is used, then personal access token must be used in scripts (such as those used for DataSHIELD)

### Two factor authentication (2FA)

Two factor authentication adds an additional layer of security by sending a code to user's device that they must enter in addition to their password. In Opal, is it only available if an external authentication provider is not used (but that provider may allow their own 2FA).

Armadillo initially offered FusionAuth (in fact this is the only option?). Not sure what's available now.

### Personal Access Tokens

Opal offers the option to use Personal Access Tokens for users to authenticate. The advantages to this are:

* it is easy to revoke them in case they are accidentally uploaded to Github.
* the scope of the token can be limited (e.g. to a single data set) which limits what could be accessed should the token fall into the wrong hands

## Back up and restore

To assist in a scenario where a server hosting data suffers a problem, it is recommended to back up the data. This platform specific

## Scaling, load balancing

What data and what are you doing to it? See "resources"

# Opal and the OBiBa suite
Opal is the first system to be developed that supported DataSHIELD and as such it has a large number of users combined with many years of improvements. Opal allows users to upload a dataset to its database; or provide connections to separate databases or computing infrastructure. Access to these datasets and connections can be managed in Opal. To provide DataSHIELD functionality, Opal extracts data and places it in a DataSHIELD R session running on a Rock R server, managing incoming commands from the client side. Finally, Opal allows users to apply harmonisation code to raw data that is held in its database. All of this can be managed either through a web interface or via an API from R.

Opal can be deployed as a stand alone application on Linux based systems or can be run as a Docker container to simplify set up and maintenance.

There are many more complex features of Opal, which are not mentioned here to keep things simple. They mainly offer benefits in terms of integrating with other OBiBa products such as Mica to improve the cataloging and data curation experience. Opal is a good choice for consortia that prefer a web interface for managing their software, and who need some of the more complex cataloging features.

A more detailed overview of Opal can be found here: https://opaldoc.obiba.org/en/latest/index.html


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
