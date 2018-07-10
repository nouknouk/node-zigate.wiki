# installation:

## dependencies

This module depends on node module [serialport](https://github.com/node-serialport/node-serialport), which is based on a native module (compiled by node-gyp). Therefore, some build tools must be present on your machine, to make the installation successfull (please refer to the [installation documentation of serialport](https://github.com/node-serialport/node-serialport#installation-instructions))

# download & install node-zigate module:

For the moment, no npm repository is available for node-zigate ; fetch it directly from git

```
npm install git+https://git@github.com/nouknouk/node-zigate.git
```

# test:

Once installed (and a zigate USB stick plugged into your computer), you can make a quick test by running one of the scripts present in the test folder:

```
node test/test-driver.js

# equivalent to:

npm test
```


