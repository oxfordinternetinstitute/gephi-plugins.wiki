**How to create an interactive network:**  
_coming soon_

**Information about the project / contributing:**  
This project contains the gephi plugin code to export a network in json format, display a dialogue window to gather settings and write these to config.json.

It then places these two files (data.json and config.json) into an existing template held as a zip file in this project. That template/zip file comes the network directory in the following repository
https://github.com/oxfordinternetinstitute/InteractiveVis/tree/master/network
If anyone wishes to contribute changes to the HTML/JavaScript, please branch that repository. Thanks!

**Content of the exported folder :**

* config.js
_This json config file is generated with some information extract from the export dialog of the gephi plugin._

* css/ (style.css, tablet.css)

* data.json
_This json file contain the whole graph of your project_

* htaccess_example

* images/

* index.html

* js/
> * excanvas.js 