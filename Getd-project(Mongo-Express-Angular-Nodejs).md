> I'd like to build a project with popular javascript technical stack MEAN, record something to progress.

Git
---
Nodejs is based on git project, so please install git firstly, configuration files for .gitconfig like below, especially care about proxy config.
```
[user]
        name = Fred
        email = lishan.yu@oracle.com
[credential]
        helper = cache --timeout=3600
[push]
        default = simple
[http]
        proxy = http://<server>:<port>
``` 

Nodejs
---
Download for nodejs website, configure node and npm tool to manage node packages. some configuration for .npmrc node below.
```
registry = http://registry.npmjs.org/
proxy = <server>:<port>
https-proxy = <server>:<port>
```

Bower
---
Install Bower firstly to use `npm install -g bower` , config for project is called bower.json file and config file is .bowerrc below
```
{
        "proxy" :       "<server>:<port>",
        "https-proxy"   :       "<server>:<port>",
        "strict-ssl": false
}
```

Mongo
---
Download Mongo db for usage, bin/ it's main command tools and put these to system path route.

Warnings
---
`<script>` tag should have closed tag `</script>`, cannot use `/>` instead.

Grunt
---

Grunt init Gruntfile.js below, search plugins for grunt to register tasks.
```javascript
module.exports = function (grunt) {
    grunt.initConfig({
        pkg: grunt.file.readJSON('package.json')
    });
    grunt.registerTask('build', []);
}
```