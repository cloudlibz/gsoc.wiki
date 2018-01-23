Welcome to the Cloudlibz GSoC Ideas page!

NodeCloud

1. Re-write the core architecture
  * Even though the current architecture of the Nodecloud is modular, some of the components have been wired up so that the entire application has now become a monolith. The idea of decomposing the architecture is backed up by the fact that people will use only a particular provider at a given instance and load all the components related to all cloud providers will be an overkill for the application. Main tasks to in this idea is to identify a modular architecture where the entire core is a separate NPM module and all the cloud providers will implement the core to develop other cloud providers such as AWS, GCP, Azure etc.
  * Mentors: TBA
  * Technologies: NodeJS, AWS, GCP
2. Azure Provider
3. Rackspace Provider
4. Digital Ocean Provider
5. Ali-cloud Provider
6. NodeCloud CLI tool

GoCloud

1. Azure Provider
2. Ali-cloud Provider
3. Rackspace Provider
4. Digital Ocean Provider
5. GoCloud CLI tool

CLocal-Google
1. Emulation engine for Google Cloud

CLocal-Azure
1. Emulation engine for Azure
2. 

CLocal-Ali
1. EMulation engine for AliCloud