# Armadillo

Armadillo (led by UMCG):

Current implementation

While the pieces were in place for Armadillo during Period 1, during the second period the functionality of Armadillo has undergone considerable improvement:

Delegated authentication can be provided via [ELIXIR](https://elixir-europe.org/services/compute/aai) to allow users to have a single sign on for all nodes
Architectural changes to allow the usage of profiles as described for Opal. This includes the provision of a central analysis server that is compatible with profiles ([JupyterHub](https://github.com/molgenis/molgenis-ops-helm/tree/master/charts/jupyterhub))
Development of data upload tools to check data sets against a defined data model and check each variable for quality and consistency ([dsUpload](https://lifecycle-project.github.io/ds-upload))
Provide a variety of installation options: on a VM ([with Ansible](https://galaxy.ansible.com/molgenis/armadillo)) or Kubernetes cluster ([via Helm chart)](https://github.com/molgenis/molgenis-ops-helm/tree/master/charts/molgenis-armadillo)
We implemented profiles within Armadillo in version 2.0 (https://github.com/molgenis/molgenis-service-armadillo/releases/tag/armadillo-service-2.0.0). This allows users to use different RServer deployments both with Kubernetes and VM-based deployments.

Armadillo initially offered FusionAuth (in fact this is the only option?). Not sure what's available now.

## Deployment method

Armadillo offers the following options for deployment:
- Virtual Machine ([with Ansible](https://galaxy.ansible.com/molgenis/armadillo))
- Kubernetes cluster ([via Helm chart)](https://github.com/molgenis/molgenis-ops-helm/tree/master/charts/molgenis-armadillo)
- docker-compose


