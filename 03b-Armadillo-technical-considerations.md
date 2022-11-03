# Armadillo

Armadillo (led by UMCG):

Current implementation

While the pieces were in place for Armadillo during Period 1, during the second period the functionality of Armadillo has undergone considerable improvement:


## Deployment method

Armadillo offers the following options for deployment:
- Virtual Machine ([with Ansible](https://galaxy.ansible.com/molgenis/armadillo))
- Kubernetes cluster ([via Helm chart)](https://github.com/molgenis/molgenis-ops-helm/tree/master/charts/molgenis-armadillo)
- docker-compose

## Authentication

Delegated authentication can be provided via [ELIXIR](https://elixir-europe.org/services/compute/aai) to allow users to have a single sign on for all nodes

Armadillo initially offered FusionAuth (in fact this is the only option?). Not sure what's available now.
