Welcome to the crystal wiki! 

Pre-Requirements

**- Maven**
**- Jdk 8**

Those are the only pre-requirements to be able to run and compile crystal, you only need to define your alfresco node or load-balancer as the target for crystal.

## # Running Crystal

Cristal has 2 user interfaces:

### 1 - crystal-backoffice 
A Jenkins instance pre-configured with Jmeter plugins) where you can issue or schedule the execution of the performance-tests. Crystal backoffice is configured to run on port 6080.

To start the backoffice application `# ./startCrystalBo.sh`

### 2 - crystal 

The main front-end is a business intelligence application based on the Pentaho BA Server (v6.0.1-386).

To start the server simply run `./startCrystalBi.sh`.

You can check the log trail executing `tailf ./Dependencies/biserver-ce/tomcat/logs/catalina.out`.
Please remember that the Pentaho BA Server requires 4Gb of RAM for its execution.
The Pentaho BA Server is available at port 8080 by default (`http://localhost:8080/pentaho`).

After the server has been started you can access to the Crystal dashboards using the URL `http://localhost:8080/crystal`.

To stop the server you can simply execute `./stopCrystalBi.sh` from a terminal.
