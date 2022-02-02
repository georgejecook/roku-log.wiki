## Register loggers for each screen/view/class

In each of your components, classes, etc you wish to log, create a logger. For example:

**Brigherscript**
```
  class AnalyticsManager
    function new()
      m.log = new log.Logger("AnalyticsManager")
    end function

  end class
```

**Brightscript**
```
    function init()
      m.log = log_Logger("AnalyticsManager")
    end function
```


Once you have registered a logger, you can invoke the logging methods.

## logging

Once you have created a log instance, you can call the following functions:

 - `m.log.error`
 - `m.log.warn`
 - `m.log.info`
 - `m.log.method`
 - `m.log.verbose`
 - `m.log.debug`

All logging methods have the same signature, allowing for a message, and 9 values:

```
m.log.xxx(message, value1, value2, value3, value4, value5, value6, value7, value8, value9)
```

e.g.

```
m.log.info("Received data", json.result, "http call", m.top.uri)
```

Note, you do not have to worry about converting values into string; `roku-log` will do this for you safely.


# PreProcessing logs to remove in prod, or add line numbers (requires transpilation with bsc - brighterscript compiler):

To get the most out of the `roku-log`, you should use bsc to compile your project, and use the `roku-log-bsc-plugin` by:

1. `npm i roku-log-bsc-plugin --save-dev`
2.  adding the following to your bsconfig.json:

```
  "plugins": [
    "roku-log-bsc-plugin"
  ],
```

## To remove log calls from an app, entirely

Add the following to your `bsconfig.json` (if you have plugins already, append the plugin value)

```
  "plugins": [
    "roku-log-bsc-plugin"
  ],
  "rokuLog": {
    "strip": true
  }
```

## To Ensure the pkg path is inserted into each log call in your app:

Add the following to your `bsconfig.json` (if you have plugins already, append the plugin value)

```
  "plugins": [
    "roku-log-bsc-plugin"
  ],
  "rokuLog": {
    "insertPkgPath": true
  }
```

This method is extremely useful, and is fully compatible with the vscode brightscript IDE plugin's `brightscript.output.hyperlinkFormat` settings, for both brightscript and brighterscript projects

e.g. put the follwing in your vscode settings:

```
  "brightscript.output.hyperlinkFormat": "FilenameAndFunction",
```
