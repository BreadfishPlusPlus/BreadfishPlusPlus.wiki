```js
// ==UserScript==
// @name            Breadfish++-DEV
// @version         4.0.0
// @run-at          document-end
// @namespace       https://brpp.ga
// @match           *://breadfish.de/*
// @exclude         *://breadfish.de/acp/*
// ==/UserScript==

function bpp_init() {
    var script = document.createElement('script');
    script.type = 'text/javascript';
    script.src = "https://127.0.0.1:8080/breadfishplusplus.js?"+Math.random();
    var head = document.getElementsByTagName('head')[0];
    if(head) head.appendChild(script);
}
bpp_init();

```