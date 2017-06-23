Via [#19](https://github.com/KoryNunn/righto/issues/19)

Write a file

## Promises:

```javascript
function writeFile(path, file) {
    return new Promise((resolve, reject) => {
        fs.writeFile(path, file, (error, result) => {
            if (error) {
                reject(error);
            } else {
                resolve(result);
            }
        }
    }
}

writeFile('./path.ext', 'someFile')
    .then(result => console.log(result))
    .catch(error => console.log(error));
```

## Righto:

```javascript
var written = righto(fs.writeFile, './path.ext', file);

written(function(error){
    // ...
});
```