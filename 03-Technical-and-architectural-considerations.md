In the same way that there can be a large variation in personnel, there can be a large difference in the hardware set ups available. Examples of things to consider:

## Operating systems

Windows is not generally supported by any of the platforms that can provide DataSHIELD functionality. Ubuntu or Redhat Linux are preferred. Furthermore, use of containerisation technologies such as Docker and Kubernetes provide advantages although not all institutions are willing to use them. This reluctance can be due to a caution around adopting new ways of doing things or a lack or local expertise. 

*TODO why is Docker good*
Not using Docker makes it more challenging to have a working set up, and it can be harder to upgrade the R components.

## Scaling, load balancing

What data and what are you doing to it? See "resources"

## Location of infrastructure

Generic VM infrastructure where there is more freedom, or if the server has to remain within the secure environment?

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
