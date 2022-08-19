In the same way that there can be a large variation in personnel, there can be a large difference in the hardware set ups available. Examples of things to consider:

## Operating systems and containerisation

Windows is not generally supported by any of the platforms that can provide DataSHIELD functionality. Ubuntu or Redhat Linux are preferred. In the past, the different software components that are needed to run DataSHIELD had to be installed onto a server or virtual machine. For example, a database is needed to hold the data, so this would need to be installed, and then configured to work as required. Other libraries such as Java might need to be installed. This made it complex because there was scope for different versions of software and how they are set up. These variations could either be left for each group to resolve as best they can, or by providing very detailed documentation. This would require instructions like:

> Using apt, you can install Java 8 via the following sequence of commands:
> ```
> sudo add-apt-repository ppa:webupd8team/java
> sudo apt-get update
> sudo apt-get install oracle-java8-installer
> ```

To maintain this took a lot of effort and still left scope for errors in interpreting the many pages of instructions.

An attempt to address this has been made through the use of *containerisation* technologies such as Docker and Kubernetes. These provide advantages although not all institutions are willing to use them. This reluctance can be due to a caution around adopting new ways of doing things or a lack or local expertise. 

Containers allow a developer to package up an application with all of the parts it needs, such as libraries and other dependencies, and ship it all out as one package. Furthermore, the interaction and configuration between all the containers needed to run DataSHIELD can be specified in a machine readable file. As long as the host server is running a container platform like Docker or Kubernetes, they can reproduce a standard configuration.


Not using Docker makes it more challenging to have a working set up, and it can be harder to upgrade the R components.

## Scaling, load balancing

What data and what are you doing to it? See "resources"

## Location of infrastructure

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
