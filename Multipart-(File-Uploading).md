Multiparting is the best way to upload a files.If user need to send file to a server using JSRMI, First you have to rename the function for identify."Multi_" is the keyword to switch for multipart.
Create a controller that named "fileuploader.js" and copy the code bellow 
Don't forget to create folder for file uploading.
```js
var fs = require("fs");
module.exports = function () {
    this.Multi_upload = async function (file) {
        fs.rename(file.path, __dirname + '/../uploads/' + file.name, function () {
            console.log({ success: true, message: 'File uploaded successfully', fileName: __dirname + '../uploads/' + file.name });
        });
    }
}
```
Here is the HTML part
```html
<input id="image-file" type="file" onchange="SavePhoto(this)">
<script src="/jsrmi.js"></script>
<script>
    var file = new jsrmi("fileuploader");
    function SavePhoto(e) {
           file.upload(e.files[0]).then(() => {
               console.log("File Uploaded");
           });
    }
</script>
```
You can catch upload errors from the ```.catch((err)=>{});```
## Isn't that easy ?