```js
// ==UserScript==
// @name            Breadfish++DEV
// @description     Eine Zusammenfassung von Erweiterungen für breadfish.de
// @author          Martin Rump
// @version         3.0.0
// @namespace       http://maddin.cc
// @match           *://forum.sa-mp.de/*
// @exclude         *://forum.sa-mp.de/acp/*
// ==/UserScript==

function bpp_init()
{
	var script = document.createElement('script');
	script.type = 'text/javascript';
	script.src = "http://127.0.0.1:8080/breadfishplusplus.js?"+Math.random();
	var head = document.getElementsByTagName('head')[0];
	if(head) head.appendChild(script);
}

bpp_init();

```