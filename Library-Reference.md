# JSimple Library Reference
`JSimple.log`:
```js
JSimple.log.print("Logs to the console.");
JSimple.log.warn("Prints a warning in the console.");
JSimple.log.err("Prints an error in the console.");
```
`JSimple.math`:
```js
JSimple.math.add(1, 2); // returns 3
JSimple.math.subtract(4, 2); // returns 2
JSimple.math.multiply(3, 12); // returns 36
JSimple.math.divide(12, 3); // returns 4
```
`JSimple.url`:
```js
JSimple.url.curUrl(); // returns the current url
JSimple.url.encode("geo-mzn.github.io/bettermcf"); // returns geo-mzn.github.io%2Fbettermcf
JSimple.url.decode("geo-mzn.github.io%2Fbettermcf"); // returns geo-mzn.github.io/bettermcf
```
### This library is still pretty barebones, so you'll have to wait for new stuff or contribute.