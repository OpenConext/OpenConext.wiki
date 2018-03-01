# Installation instructions

We are in the middle of the migration towards Ansible for installation/deplopyment of OpenConext.

## Ansible based installation
Installation Intructions for the new Ansible based OpenConext installation can be found in the Deploy repository of OpenConext: https://github.com/OpenConext/OpenConext-deploy

The Vagrant installation of the Ansible based installation scripts can be used by developers and for setting up a local demo OpenConext environment.

## Non Ansible based installation

The non Ansible based installation is useful when setting up an OpenConext environment for a Proof-of-Concept and for installing OpenConext on a separate (non-local) system.



### Installation requirements

- Installing the non Ansible based OpenConext requires a comprehensive understanding of Linux, Apache, PHP, and Shibboleth, as well as an understanding of how to take advantage of federated technologies.
- VM instance running CentOS 6 or RedHat EL6
- JDK 1.4 or higher (make sure JAVA_HOME is properly set in your environment)
- The account used for the installation should have sudo rights (not the default after a clean install). See http://wiki.centos.org/TipsAndTricks/BecomingRoot for more information.
- In order to install OpenConext-VM you either need a VM running CentOS 6 or RedHat EL6, or a regular machine preferably running on of these distributions. Using a VM is especially easy when wanting to experiment with OpenConext on a machine that uses a different OS (Windows or Mac) or to keep the OpenConext installation completely separate from the machine itself by confining it to a VM.  This VM is not quite an environment suitable for deployment, but it will give you an idea of the platform. Installing OpenConext using the script on a RedHat or CentOS based machine should take about 30 minutes.

### Installation of the OpenConext VM
Installing the components is optional at install time. (Though not installing some components, e.g. Engine or ServiceRegistry may render the OpenConext demo useless). By default the install script assumes all host names will be set up as [componentname].demo.openconext.org, and will create server certificates automatically accordingly. To use the demo platform with your own host name(s) and/or certificates, an option is provided at install time.

Installation Instructions of the OpenConext VM can be found at https://github.com/OpenConext/OpenConext-vm 

See [Connecting a Service Provider](https://github.com/OpenConext/OpenConext/wiki/Connecting-a-Service-Provider) to OpenConext for the associated steps to connect your first SP. Pointers to Advanced Settings are also available.
