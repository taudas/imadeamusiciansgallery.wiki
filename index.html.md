```
index.html and links.html for the musicians gallery app with comments
63 lines (62 sloc)  2.21 KB
  
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>You Must Listen to Dangling Ganglion</title>
</head>
<body style="background-color: #16161d">

/* first show a welcome phrase and the bandcamp link */
<div>
<center><h1><a style="color:#f44336" href="https://dangling-ganglion.bandcamp.com/">Welcome to the Musician's Gallery</br>Visit Dangling Ganglion on Bandcamp</a></center></h1>
</div>

/* next this div and script shows the specified iframe from cloudflare - note the hard-coded video uid to show a default video */
<div style="position: relative; padding-top: 74.8936170212766%;">
<iframe id="id"
 src=""
 style="border: none; position: absolute; top: 0; left: 0; height: 100%; width: 100%;"
 allow="accelerometer; gyroscope; autoplay; encrypted-media; picture-in-picture;"
 allowfullscreen="true">
</iframe></div>
<script>
var iframeUrl = "https://iframe.videodelivery.net/b613353b23374c8d9e2bd325d460c453";
var baseUrl = "https://iframe.videodelivery.net/";
var urlParams = new URLSearchParams(window.location.search);
urlParams = urlParams.toString();
if (urlParams) {var iframeUrl = baseUrl + urlParams};
document.getElementsByTagName("iframe")[0].src = iframeUrl ;
</script>

/* this script implements including an external file */
<script>
function includeHTML() {
 var z, i, elmnt, file, xhttp;
 /* Loop through a collection of all HTML elements: */
 z = document.getElementsByTagName("*");
 for (i = 0; i < z.length; i++) {
   elmnt = z[i];
   /*search for elements with a certain atrribute:*/
   file = elmnt.getAttribute("w3-include-html");
   if (file) {
     /* Make an HTTP request using the attribute value as the file name: */
     xhttp = new XMLHttpRequest();
     xhttp.onreadystatechange = function() {
       if (this.readyState == 4) {
         if (this.status == 200) {elmnt.innerHTML = this.responseText;}
         if (this.status == 404) {elmnt.innerHTML = "Page not found.";}
         /* Remove the attribute, and call this function once more: */
         elmnt.removeAttribute("w3-include-html");
         includeHTML();
       }
     }
     xhttp.open("GET", file, true);
     xhttp.send();
     /* Exit the function: */
     return;
   }
 }
}
</script>

/* this div has the included pre-generated set of links */
<div style="display:table; margin-right: auto; margin-left:auto;" w3-include-html="./links.html"></div>
<script>includeHTML();</script>

</body>
</html>

cat links.html
<a href="http://danglingganglion.com/?1d318a77528e45fba4d1c45b09ffd514"><img width="20%" src="https://videodelivery.net/1d318a77528e45fba4d1c45b09ffd514/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?a199fa70fb7b4c2c8b899559cffc879d"><img width="20%" src="https://videodelivery.net/a199fa70fb7b4c2c8b899559cffc879d/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?d6700573d29c4da380485b7ee7594051"><img width="20%" src="https://videodelivery.net/d6700573d29c4da380485b7ee7594051/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?6a35e8df36ef90c5a63117cd1a8af3cc"><img width="20%" src="https://videodelivery.net/6a35e8df36ef90c5a63117cd1a8af3cc/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?b6bed22da7134ee8a6101c0f1f110773"><img width="20%" src="https://videodelivery.net/b6bed22da7134ee8a6101c0f1f110773/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?02cc8888e9fc437b9371489ccf5b2fa2"><img width="20%" src="https://videodelivery.net/02cc8888e9fc437b9371489ccf5b2fa2/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?a49e049f44f04a62b9fd38b29eec2758"><img width="20%" src="https://videodelivery.net/a49e049f44f04a62b9fd38b29eec2758/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?016df181039345b482e7be5433e23ccf"><img width="20%" src="https://videodelivery.net/016df181039345b482e7be5433e23ccf/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?b1263f25167f4be48bc88de9c14242d1"><img width="20%" src="https://videodelivery.net/b1263f25167f4be48bc88de9c14242d1/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?b1d28f45ff934665a1d94e784e7d1aa9"><img width="20%" src="https://videodelivery.net/b1d28f45ff934665a1d94e784e7d1aa9/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?0b94ed4574724184a8b96f781e51cb63"><img width="20%" src="https://videodelivery.net/0b94ed4574724184a8b96f781e51cb63/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?5eef7d74fadc4186881b5da05f023e16"><img width="20%" src="https://videodelivery.net/5eef7d74fadc4186881b5da05f023e16/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?cfa27f1f491641e0a63359ae7ff1a1b5"><img width="20%" src="https://videodelivery.net/cfa27f1f491641e0a63359ae7ff1a1b5/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?01cbf1fb62b848c0b4937449c0080f92"><img width="20%" src="https://videodelivery.net/01cbf1fb62b848c0b4937449c0080f92/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?41076d84d4cd4d2e9a68a9398a80c3e8"><img width="20%" src="https://videodelivery.net/41076d84d4cd4d2e9a68a9398a80c3e8/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?6c8e39ea59c64e03a4661d0eeb213724"><img width="20%" src="https://videodelivery.net/6c8e39ea59c64e03a4661d0eeb213724/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?7433783130e74dd5beb8f2485e3c6cab"><img width="20%" src="https://videodelivery.net/7433783130e74dd5beb8f2485e3c6cab/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?e86df0698a5b4085a9332aeb391d4289"><img width="20%" src="https://videodelivery.net/e86df0698a5b4085a9332aeb391d4289/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?725478f401ad9acba25751155dddabd8"><img width="20%" src="https://videodelivery.net/725478f401ad9acba25751155dddabd8/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?609eec0aa6a3441fab3b5a23db678edf"><img width="20%" src="https://videodelivery.net/609eec0aa6a3441fab3b5a23db678edf/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?56cb4d8563c044f49f05b2a14e4dfb95"><img width="20%" src="https://videodelivery.net/56cb4d8563c044f49f05b2a14e4dfb95/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?21575e82aeb14e988edc53dd77e45a23"><img width="20%" src="https://videodelivery.net/21575e82aeb14e988edc53dd77e45a23/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?992c4607e482485a859b67ab63e3147f"><img width="20%" src="https://videodelivery.net/992c4607e482485a859b67ab63e3147f/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?67467b660e0c49ecaa65d20093ad3b5a"><img width="20%" src="https://videodelivery.net/67467b660e0c49ecaa65d20093ad3b5a/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?a0eb936324884e8f86d6fa54fa924d15"><img width="20%" src="https://videodelivery.net/a0eb936324884e8f86d6fa54fa924d15/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?6ad04ead3df648309d6d63a3a7fdc101"><img width="20%" src="https://videodelivery.net/6ad04ead3df648309d6d63a3a7fdc101/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?1e8f40dba2174e1e8053d0d332df7381"><img width="20%" src="https://videodelivery.net/1e8f40dba2174e1e8053d0d332df7381/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?d98b60a526004383aacd91e6f3856cb4"><img width="20%" src="https://videodelivery.net/d98b60a526004383aacd91e6f3856cb4/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?b613353b23374c8d9e2bd325d460c453"><img width="20%" src="https://videodelivery.net/b613353b23374c8d9e2bd325d460c453/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?4953bb0715f26214b63969a539648035"><img width="20%" src="https://videodelivery.net/4953bb0715f26214b63969a539648035/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?cb2bd91ae5d446fd9cfa67663f9ae5cb"><img width="20%" src="https://videodelivery.net/cb2bd91ae5d446fd9cfa67663f9ae5cb/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?8463a51119bc416aa728d0b3aac0e5c5"><img width="20%" src="https://videodelivery.net/8463a51119bc416aa728d0b3aac0e5c5/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?e4a36dc8fad741549a89878154130fd6"><img width="20%" src="https://videodelivery.net/e4a36dc8fad741549a89878154130fd6/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?1ff7b7360b7a4e608f3990d6e74316fc"><img width="20%" src="https://videodelivery.net/1ff7b7360b7a4e608f3990d6e74316fc/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?d7d13cf3f0d44f3197a59894ee06a86b"><img width="20%" src="https://videodelivery.net/d7d13cf3f0d44f3197a59894ee06a86b/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?a7f41ddc63bd452e3d900a425905b433"><img width="20%" src="https://videodelivery.net/a7f41ddc63bd452e3d900a425905b433/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?02fbfb624e8144bda7196e9ef2cb2da0"><img width="20%" src="https://videodelivery.net/02fbfb624e8144bda7196e9ef2cb2da0/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?9c72a71e565049159622bff03396d8ec"><img width="20%" src="https://videodelivery.net/9c72a71e565049159622bff03396d8ec/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?440a034412174fa8840d8c3eb7dc64f6"><img width="20%" src="https://videodelivery.net/440a034412174fa8840d8c3eb7dc64f6/thumbnails/thumbnail.jpg"></a>
<a href="http://danglingganglion.com/?f98aae41749847baa84fde6416d3d6c6"><img width="20%" src="https://videodelivery.net/f98aae41749847baa84fde6416d3d6c6/thumbnails/thumbnail.jpg"></a>


```

