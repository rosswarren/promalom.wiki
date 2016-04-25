Work in progress!

### Promise.reduce

Example usage with bluebird

```js
Promise.reduce(["file1.txt", "file2.txt", "file3.txt"], function(total, fileName) {
    return fs.readFileAsync(fileName, "utf8").then(function(contents) {
        return total + parseInt(contents, 10);
    });
}, 0).then(function(total) {
    //Total is 30
});
```

Example usage without

```js
Promise.all(["file1.txt", "file2.txt", "file3.txt"].map(function(fileName) {
    return fs.readFileAsync(fileName, "utf8").then(function(contents) {
        return parseInt(contents, 10);
    });
})).then(function(totals) {
    return totals.reduce(function(total, fileTotal) {
        return total + fileTotal;
    }, 0);
}).then(function(total) {
    // Total is 30
});
```

Or with ES6

```js
Promise.all(["file1.txt", "file2.txt", "file3.txt"].map(fileName => {
    return fs.readFileAsync(fileName, "utf8").then(contents => parseInt(contents, 10));
})).then(totals => {
    return totals.reduce((total, fileTotal) => total + fileTotal)
}).then(total => {
    // Total is 30
});
```

## Caveats

`Promise.reduce` will start calling the reducer as soon as possible, this is why you might want to use it over `Promise.all` (which awaits for the entire array before you can call `Array#reduce` on it).
