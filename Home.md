**How to create an interactive network:**  
_coming soon_

**Information about the project / contributing:**  
This project contains the gephi plugin code to export a network in json format, display a dialogue window to gather settings and write these to config.json.

It then places these two files (data.json and config.json) into an existing template held as a zip file in this project. That template/zip file comes the network directory in the following repository
https://github.com/oxfordinternetinstitute/InteractiveVis/tree/master/network
If anyone wishes to contribute changes to the HTML/JavaScript, please branch that repository. Thanks!

**What are the others technologies used to generate the page ?**

* **FancyBox** : fancybox is a tool for displaying images, html content and multi-media in a Mac-style "lightbox" that floats overtop of web page. (Licensed under both MIT and GPL licenses). It's used to display node information. More information : [official website](http://fancybox.net/)

* **excanvas** : Used to be abble to use the html5 render canvas under Internet explorer. More info : [http://excanvas.sourceforge.net/](http://excanvas.sourceforge.net/)

* **sigma.js** : Used to draw the graph, sigma is a jquery library to display graph inside a browser using html5 and javascript. More info : [http://sigmajs.org/]