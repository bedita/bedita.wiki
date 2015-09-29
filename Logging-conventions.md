## Sources

 * http://commons.apache.org/proper/commons-logging/guide.html#Message%20Priorities/Levels 
 * https://docs.jboss.org/process-guide/en/html/logging.html
 * http://stackoverflow.com/questions/2031163/when-to-use-log-level-warn-vs-error

## Conventions

### Levels

Definitions, examples and actions:

 * **debug** detailed information on the flow through the system (rest request/response) -> no action
 * **info** interesting/useful runtime events (service start/stop, configuration assumptions) -> no action
 * **warn** runtime situations undesirable or unexpected, but not necessarily "wrong", anything that can potentially cause application oddities, resumable errors (retrying an operation, use of deprecated APIs, poor use of API, missing secondary data) -> analyze to find potential errors
 * **error** runtime error fatal to the operation but not the service or application (cant open a required file, missing data) -> intervention needed from developer, user ora sysadmin
 * **fatal** critical/severe error forcing a shutdown of service/application, risk of data loss/corruption (db connection error) -> immediate action from sysadmin or developer

### Log files

Cake convention on files, usually each level logged in a file with same name: **debug ** level is found in _debug.log_ files, **warn** in _warn.log_ and so on...exceptions:
 * **debug** and **info** could be both in _debug.log_
 * **error** and **fatal** could be in same _error.log_