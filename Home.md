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
The Pentaho BA Server is available at port 9090 (`http://localhost:9090/pentaho`).

After the server has been started you can access to the Crystal dashboards using the URL `http://localhost:9090/crystal`.

To stop the server you can simply execute `./stopCrystalBi.sh` from a terminal.

### 3 - Alfresco
To sucessfully run your tests you need to have the rmi server hostname specified on your catalina OPTS. This is because jmeter relies on RMI communication with alfresco to extract the mbeans jmx information. See example below.
 
CATALINA_OPTS="${CATALINA_OPTS} -Djava.rmi.server.hostname=\<your_alfresco_hostname_or_ip\> -Xms3G -Xmx3G -XX:MaxPermSize=512m -Dcom.sun.management.jmxremote"

### 4 - Firefox, Chrome and Selenium

Depending on your browser version of Firefox (or chrome) you may need to update your selenium-driver. Currently Crystal ships with the latest version of the firefox driver 2.48.2 that is suitable for Firefox 43.0.3. If you need to update your selenium driver, simply replace the jar file (selenium-firefox-driver-2.48.2.jar) with a newer version. This file is located under dependecies/jmeter/lib.

### 5 - Disable your CSRF Token Filter in share

Some of the Jmeter requests can be wrongly seen as attacks by share CSRFPolicy Filter. Before running the share automation tests make sure you disable the CSRF Token Filter on your share-config-custom.xml.

<!-- Disable the CSRF Token Filter -->

```xml 
<config evaluator="string-compare" condition="CSRFPolicy" replace="true">
      <filter/>
</config>
```

### 6 - Jenkins

To run a test via Jenkins go to `http://localhost:6080`. Then click on ```alfresco-jtests```

![Alfresco Project](https://github.com/lcabaceira/crystal/blob/master/wiki-images/jenkins1.png)

Now click on ```Configure```

![Configure Test](https://github.com/lcabaceira/crystal/blob/master/wiki-images/jenkins2.png)

Populate all parameters according to your installation. 

![Configure Test and Save changes](https://github.com/lcabaceira/crystal/blob/master/wiki-images/jenkins3.png)

Save the changes and click on ```Build with Parameters```

![Ready to run the test](https://github.com/lcabaceira/crystal/blob/master/wiki-images/jenkins4.png)

We are now ready to run the test. Double check the parameters are correct and click on ```Build```

![Start the test](https://github.com/lcabaceira/crystal/blob/master/wiki-images/jenkins8.png)

The test will start running, to check on progress click on the build number i.e.

![Select build number](https://github.com/lcabaceira/crystal/blob/master/wiki-images/jenkins6.png)

Then click on ```Console Output``` to monitor test progress

![Console Output](https://github.com/lcabaceira/crystal/blob/master/wiki-images/jenkins7.png)