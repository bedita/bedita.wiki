## Sources

 * http://commons.apache.org/proper/commons-logging/guide.html#Message%20Priorities/Levels 
 * https://docs.jboss.org/process-guide/en/html/logging.html
 * http://stackoverflow.com/questions/2031163/when-to-use-log-level-warn-vs-error

## Conventions

### Levels

 * **debug** to people more than just developers (IT, sysadmins, etc) - no action
 * **info** generally useful information to log (service start/stop, configuration assumptions, etc). Info I want to always have available but usually dont care about under normal circumstances. This is my out-of-the-box config level
 * **warn** anything that can potentially cause application oddities, but for which I am automatically recoverring (such as switching from a primary to backup server, retrying an operation, missing secondary data, etc)
 * **error** any error which is fatal to the operation but not the service or application (cant open a required file, missing data, etc). These errors will force user (administrator, or direct user) intervention. These are usually reserved (in my apps) for incorrect connection strings, missing services, etc.
 * **fatal** any error that is forcing a shutdown of the service or application to prevent data loss (or further data loss). I reserve these only for the most heinous errors and situations where there is guaranteed to have been data corruption or loss.

### Log files

Each level should be logged in a file with same name: debug level is found in debug.log files, warn in warn.log and so on...
