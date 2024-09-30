Guide to use nyx-logger

```js
// Import the module
const log = require('nyx-logger');

//Set file path
logfile.set_log_file("../your/path/log.txt");

// Log an information message
log(“info”, 'This is an information message.');

// Log a sucess message
log(“done”, 'This is a sucess message.');

// Log a warning message
log(“warn”, 'This is a warning message.');

// Log an error message
log(“err”, 'This is an error message.');

// Log a developer message
log(“dev”, 'This is a developer message.');
```
