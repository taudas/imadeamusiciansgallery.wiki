```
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
</html>```

