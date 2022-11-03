# Opal and the OBiBa suite
Opal is the first system to be developed that supported DataSHIELD and as such it has a large number of users combined with many years of improvements. Opal allows users to upload a dataset to its database; or provide connections to separate databases or computing infrastructure. Access to these datasets and connections can be managed in Opal. To provide DataSHIELD functionality, Opal extracts data and places it in a DataSHIELD R session running on a Rock R server, managing incoming commands from the client side. Finally, Opal allows users to apply harmonisation code to raw data that is held in its database. Opal can be managed either through a web interface or via an API.

Opal can be deployed as a stand-alone application on Linux based systems or can be run as a Docker container to simplify set up and maintenance.

There are many more complex features of Opal, which are not mentioned here to keep things simple. They mainly offer benefits in terms of integrating with other OBiBa products such as Mica to improve the cataloging and data curation experience. Opal is a good choice for consortia that prefer a web interface for managing their software, and who need some of the more complex cataloging features.

A more detailed overview of Opal can be found here: https://opaldoc.obiba.org/en/latest/index.html

## Deployment method

There is no OBiBa preference regarding the different deployment methods

System package (.deb, .rpm)
Docker container

Nevertheless, to avoid heterogeneity in a consortium and to facilitate support, Docker is probably the best choice

Upgrade tasks are integrated to the Opal application


## Reverse Proxy

Always access through a reverse proxy (Apache2 or Nginx)

Recommended settings (headers, cipher suites, protocols, SSL certificate)
IP white listing when possible

## Database choice

Although SQL databases are popular, MongoDB is preferred

Schemaless, then easier to manage changing datasets
Number of columns is very limited in SQL databases (<1000)
Binary data management (images etc.) is better with the built-in MongoDB file store (GridFS)

## Authentication

### Different user registries

Opal internal user registry + 2FA
OpenID Connect provider, recommended for CAS

For Opal, another application called [Agate](https://agatedoc.obiba.org/en/latest/) is available that can provide this central authentication.
**TO DO** point of confusion around Agate providing OAuth2/OpenID connect flow and Opal saying it can use Keycloak
### 2FA
In Opal, 2FA is only available if an external authentication provider is not used (but that provider may allow their own 2FA).

### Personal Access Tokens
Preferred authentication method for DataSHIELD is the Personal Access Token
In Opal, if an external identity provider is used, then personal access token must be used in scripts (such as those used for DataSHIELD)
Revocable
Time limits, disabled when not used, end of life
Authorizations scope, by project and services