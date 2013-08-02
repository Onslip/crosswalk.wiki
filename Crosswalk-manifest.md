Crosswalk currently follows the manifest format used by [Chromium packaged applications](http://developer.chrome.com/apps/manifest.html).

However, many of the features are not yet supported in Crosswalk

As of crosswalk-1.28.1.0, crosswalk does not support background event page in this release.

In order to specify the launch path of a web application, one should add field below to manifest.json file:
```
"app": {   
    "launch": {   
      "local_path": "calculator.html"    
    }   
}
```

# Creating an application package

# Launching an application
