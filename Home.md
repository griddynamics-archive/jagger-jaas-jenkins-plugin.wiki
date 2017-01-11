## Jagger jaas jenkins plugin Documentation

This plugin is needed for running jagger tests over JaaS from Jenkins.

### Parameters list:
* **jaasEndpoint** - JaaS endpoint URL (URL must begin with 'http://').
* **testProjectUrl** - path (URL) to the jar with your test project (URL must begin with 'file://', or 'http(s)://').   
Parameter is optional. If not specified, test from running Jagger environment will be executed. 
* **envId** - Jagger environment id.
* **loadScenarioId** - ID of load scenario to execute.
* **executionStartTimeoutInSeconds** - Execution time to start in seconds (>=0). How long JaaS will keep this job in the execution queue for this Jagger environment.


## How to build and install plug-in

* Checkout Jagger Jenkins Plug-in
 * Create your Jagger Plug-in home directory (a directory where code base will be downloaded to) and set it as an active directory:

   ```
   cd PLUG_IN_HOME
   ```

 * Checkout code using the following command:
   
   ```
   git clone git@github.com:griddynamics/jagger-jaas-jenkins-plugin.git
   ```

* Building hpi

```
mvn clean package
```

* After that check *PLUG_IN_HOME/jagger-jaas-jenkins-plugin/target/jagger-jaas-jenkins-plugin.hpi* is available.

Now it can be added as usual jenkins plugin.

> for example: simply put .hpi to $JENKINS_HOME/plugins directory. And restart jenkins.