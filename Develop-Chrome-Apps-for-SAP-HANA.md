Develop Chrome Apps for SAP HANA 
================================

You can use [node-hdb](https://github.com/SAP/node-hdb) not only to build SAP HANA applications for [Node.js](http://nodejs.org) but also for the [Chrome Platform](https://developer.chrome.com/home/platform-pillar). This tutorial explains how to create your first [Chrome App](https://developer.chrome.com/apps/about_apps) for [SAP HANA](http://www.saphana.com/welcome).

If you are new to Chrome Apps you may first walk through the [_Create Your First App_](https://developer.chrome.com/apps/first_app) tutorial.

Prerequisites
-------------

-   **[Git](http://git-scm.com/)**
    
    If you don't have git you can install it from http://git-scm.com/downloads.  

-   **[Nodejs](http://nodejs.org/)**
    
    If not already done install node from http://nodejs.org/download/. Node  ships with npm.

-   **[Browserify](http://browserify.org/)**

    Install browserify as a global npm package.

    ```bash
    npm install -g browserify
    ```

    With browserify you can use many node modules on NPM in the browser.

Bundle up `node-hdb ` for use on the Chrome Platform
------------------------------------

Browserify a tool that helps you to use many modules on NPM in the browser. In our case we will use browserify to bundle up node-hdb for use in Chrome Apps.

First we have to download or clone [node-hdb](https://github.com/SAP/node-hdb) from github and install all it's development dependencies.

```bash
git clone https://github.com/SAP/node-hdb.git
cd node-hdb
npm install
```

Now we use browserify to build a `hdb.js` bundle file to be used in the Chrome App.

```bash
browserify -r buffer -r ./lib:hdb -o ./hdb.js
```

The `hdb.js` file is now in the `node-hdb` directory.

Create your first SAP HANA Chrome App
-------------------------------------

You can use the [Chrome Dev Editor](https://chrome.google.com/webstore/detail/chrome-dev-editor-develop/pnoffddplpippgcfjdhbmhkofpnaalpg) to create a new project for your first Chrome App. Or just use your favorite  Editor.

The project structure should look like:

```
MyFirstHanaChromeApp
 |
 +-- manifest.json
 +-- background.js
 +-- window.html  
 +-- hdb.js 
 +-- app.js
 |    
 +-- assets
    |  
    +-- icon_16.png
    +-- icon_128.png  
```

You can name the root folder as you like.

### Create the manifest

Create a new file named `manifest.json` in the root directory of your  project.

```json
{
  "manifest_version": 2,
  "name": "MyFirstHanaChromeApp",
  "short_name": "MyFirstHanaChromeApp",
  "description": "My First SAP HANA Chrome App",
  "version": "0.0.1",
  "icons": {
    "16": "assets/icon_16.png",
    "128": "assets/icon_128.png"
  },
  "app": {
    "background": {
      "scripts": ["background.js"]
    }
  },
  "sockets": {
    "tcp": {
      "connect": "*:*"
    }
  }
}
```

Allow TCP connections to any network address and port.

### Create the background script

Now create a `background.js` file:

```js
chrome.app.runtime.onLaunched.addListener(function() {
  chrome.app.window.create("window.html", {
    id: "main",
    bounds: {
      width: 640,
      height: 800
    }
  });
});
```

The background script listens for the app launching, then creates the window.

### Create a window page

Create a `window.html` file with the following content:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My First SAP HANA Chrome App</title>
    <style type="text/css">
      body {
        margin: 10px;
        padding: 0;
        font-size: 14px;
        font-family: monospace;
      }
      pre {
        margin-top: 10px;
        min-height: 480px;
        max-height: 640px;
        overflow-y: auto;
        -webkit-user-select: text;
      }
    </style>
  </head>
  <body>
    <textarea cols="80" rows="4">select * from dummy</textarea><br>
    <button>Execute</button>
    <pre></pre>
    <script src="hdb.js"></script>
    <script src="app.js"></script>
    </script>
  </body>
</html>
```

This page will be displayed when your App is launched. 

### Create the application script

Now create a `app.js` file:

```js
window.onload = function () {
  var hdb = require('hdb');

  var client = hdb.createClient({
    host: 'hostname',
    port: 30015,
    user: 'username',
    password: 'secret'
  });

  var command = document.querySelector('textarea');
  var button = document.querySelector('button');
  var result = document.querySelector('pre');

  function showMessage(msg) {
    result.textContent = msg;
  }

  function showError(err) {
    showMessage(err.message);
  }

  button.onclick = function execute(){
    if (client.readyState !== 'connected') {
       return showError(new Error('Not connected'));
    }
    client.exec(command.value, function done(err, rows) {
      if (err) {
        return showError(err);
      }
      result.textContent = JSON.stringify(rows, null, 2);
    });
  };

  client.connect(function (err) {
    if (err) {
      return showError(err);
    }
  });
};
```

### Create the `hdb` bundle script

Move the previously created `hdb.js` bundle script file from the `node-hdb` folder into root folder of the Chrome App project. 

### Create the App icons

Download these images and copy them to the `assets` subfolder:

* [icon_16.png](assets/icon_16.png)
* [icon_128.png](assets/icon_128.png)

### Install the App

Go to [chrome://extensions](chrome://extensions) and enable developer mode (checkbox in the upper right corner of the page). Now click the **Load unpacked extension** button and load your App from it's project root folder.

### Launch the App

Go to [chrome://apps](chrome://apps) and click the icon of your App.

![icon_128.png](assets/icon_128.png)