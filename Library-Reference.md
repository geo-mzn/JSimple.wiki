# JSimple Library Reference
`JSimple.log`:
```js
JSimple.log.clear(); // basically console.clear();
JSimple.log.print("Logs to the console.", "TagName"); // [TagName] Logs to the console.
JSimple.log.warn("Prints a warning in the console.", "TagName"); // [TagName] Prints a warning in the console.
JSimple.log.err("Prints an error in the console.", "TagName"); // [TagName] Prints an error in the console.
```
`JSimple.math`:
```js
JSimple.math.add(1, 2); // returns 3
JSimple.math.subtract(4, 2); // returns 2
JSimple.math.multiply(3, 12); // returns 36
JSimple.math.divide(12, 3); // returns 4
```
`JSimple.browser`:
```js
JSimple.browser.curUrl(); // returns the current url
JSimple.browser.encode("geo-mzn.github.io/bettermcf"); // returns geo-mzn.github.io%2Fbettermcf
JSimple.browser.decode("geo-mzn.github.io%2Fbettermcf"); // returns geo-mzn.github.io/bettermcf
JSimple.browser.injectHtml(`<h1>Injected HTML tab</h1>`, true, "about:blank") // Creates new tab with url about:blank, and injects HTML.
```