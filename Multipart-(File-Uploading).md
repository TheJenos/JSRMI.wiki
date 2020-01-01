Multiparting is the best way to upload a files currently.If user need to send file to a server using JSRMI, First you have to rename the function for send multipart like this.

```
module.exports = function () {
    this.Multi_uploadFiles= async function (gg) {
        console.log("tst is run " + gg);
        return { fff: "ddd" };
    }
}
```

"Multi_" is the keyword to switch for multipart

```
```