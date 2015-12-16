Welcome to the crystal wiki! 

Pre-Requirements

**- Maven**
**- Jdk 8**

Those are the only pre-requirements to be able to run and compile crystal, you only need to define your alfresco node or load-balancer as the target for crystal.

## # Running Crystal

Cristal has 2 user interfaces:

### 1 - crystal-backoffice 
A Jenkins instance pre-configured with Jmeter plugins) where you can issue or schedule the execution of the performance-tests. Crystal backoffice is configured to run on port 6080  

To start the backoffice application `# ./startCrystalBo.sh`

### 2 - crystal 

The main front-end business intelligence application supported by Pentaho)

To start the business intelligence application `# ./startCrystalBi.sh`

