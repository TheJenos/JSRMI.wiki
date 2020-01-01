### Installing
First, start with adding the JSRMI to your project
```
 npm i jsrmi
```
Then import it to your project
```
 const jsrmi = require('jsrmi');
 const path = require('path');
```
After that, create a folder for controllers and configure it like this
```
app.set('controllers', path.join(__dirname, '/controllers'));
//app.set('controllers', path.join(__dirname, '/{foldername}'));
```
And now create a JS file on the controller path. This is a basic login example code of a controller
```
module.exports = function () {
    this.login = async function (Username, Password) {
        if (Username == "" || Username == undefined) throw "Invalid Username";
        if (Password == "" || Password == undefined) throw "Invalid Password";
        return (Username == "ABC" && Password == "123") ? "Login Success" : " Login Fail";
    }
}
```
Now, Connect the JSRMI to the server.
```
jsrmi.route(app);
```
For the example, i use a simple login structure and i connect my JSRMI.js client side JS on to that html.
Clinet JS -> https://raw.githubusercontent.com/gobzateloon/JSRMI/master/Js/jsrmi.js
```
app.use("/",express.static(__dirname + '/views'));
app.use("/js",express.static(__dirname + '/Js'));
```
just create the remote object like this in your html
```
<script src='/Js/jsrmi.js'></script>
<script>
var test = new jsrmi("test_controller");
//var test = new jsrmi("your controler file name without .js");
</script>
```
That's all. now you can call any method of that controller. Also you can bring exception to the clinet side.
```