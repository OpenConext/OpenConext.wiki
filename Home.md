Welcome to the OpenConext wiki!

Main website for OpenConext can be found at: [https://www.openconext.org/](https://www.openconext.org/)

# What is OpenConext
OpenConext is an open source collaboration management platform; a service that enables groups, teams, or organizations to bring together a set of federated tools such as wikis, mailing lists, or video conference software for use in a collaboration.  Individuals can log in with the credentials from their institution or organization and create groups, select applications, and begin their collaboration with others.  This page directs you to the home page that describes the OpenConext use case and the architecture of the platform.  Other pages in this wiki go in to more detail on how to deploy an OpenConext instance as well as how contribute code to the OpenConext project.

- [The OpenConext home page](https://www.openconext.org)
  Describes the fundamental use case for OpenConext and provides a short introductory video
- [Features & Components](https://www.openconext.org/features-components)
  Includes a high level architecture diagram and description of the components that make up the OpenConext platform
- [Understanding Federations](https://www.openconext.org/introduction-federated-identity-management-and-federation-models)
  A high-level technical review of federations and associated standards

# Installation instructions

We are in the middle of the migration towards Ansible for installation/deplopyment of OpenConext.

## Ansible based installation
Installation Intructions for the new Ansible based OpenConext installation can be found in the Deploy repository of OpenConext: https://github.com/OpenConext/OpenConext-deploy

The Vagrant installation of the Ansible based installation scripts can be used by developers and for setting up a local demo OpenConext environment.

## Non Ansible based installation
Installation Instructions an older version of OpenConext can be found at https://github.com/OpenConext/OpenConext-vm 

The non Ansible based installation is useful when setting up an OpenConext environment for a Proof-of-Concept and for installing OpenConext on a separate (non-local) system.

Installing the non Ansible based OpenConext requires a comprehensive understanding of Linux, Apache, PHP, and Shibboleth, as well as an understanding of how to take advantage of federated technologies.

See Connecting a Service Provider to OpenConext for the associated steps to connect your first SP. Pointers to Advanced Settings are also available.