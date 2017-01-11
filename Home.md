## Jagger jaas jenkins plugin Documentation

This plugin is needed for running jagger tests over JaaS from Jenkins.

### Parameters list:
* **jaasEndpoint** - JaaS endpoint URL (URL must begin with 'http://').
* **testProjectUrl** - path (URL) to the jar with your test project (URL must begin with 'file://', or 'http(s)://').   
Parameter is optional. If not specified, test from running Jagger environment will be executed. 
* **envId** - Jagger environment id.
* **loadScenarioId** - ID of load scenario to execute.
* **executionStartTimeoutInSeconds** - Execution time to start in seconds (>=0). How long JaaS will keep this job in the execution queue for this Jagger environment.