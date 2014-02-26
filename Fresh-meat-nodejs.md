> Background : I have several days to join a new team, between this change, My mainly topic is nodejs+angular to accomplish web application quickly.

Nodejs & Angular
---
Based on Google chrome V8 javascript engine, it not requires new language but javascript to accomplish RESTful http server like tomcat and other application servers. Angularjs is another popular javascript MVVM framework just require backend to use ajax to request data, so you can know nodejs is good artifact to be applied as a controller.

Nodejs & modules
---
Nodejs uses modules as plugin to expand functions, popular module like http, to listen http request and request as web client. For now, you must be familiar with this module called express. You can know it's not only a javascript library but also a application to add dependency to our project. Use the below command to install global express to your machine.
```bash
npm install -g express
```
Use this to enable express module to your javascript artifact.
```bash
npm install express
```
npm is node package management tool to list, add, purge your node expanded packages.

Samples
---
[getd repository](https://github.com/lishan/getd.git)
> javascript editor : Webstorm
> UI framework : semantic
> library : jquery
> nodejs artifact : express,mysql

TODO:
      + Need do research on nodejs multi module design.
      + semantic learning.
      + nodejs artifact learning.
      + Angular learning.

Write below code to create javascript web server to return some html to client.
```javascript
var express = require('express');
var app = express();
app.get('/hello.txt', function(req, res){
  var body = '<html><head><title>this is a title</title></head><body><h1>I\'m a test</h1></body></html>';
  res.setHeader('Content-Type', 'text/html');
  res.setHeader('Content-Length', Buffer.byteLength(body));
  res.end(body);
});
app.listen(3000);
console.log('Listening on port 3000');
```