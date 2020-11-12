This guide will show how a user can use the alignment tool. 

![Figur 1: Front page](https://i.imgur.com/MDunDNw.png)
Figur 1: Front page

Upload target and source schemas (files) by pressing the paper clip-icons, or the text next to them. Only supported file formats are possible to choose when uploading. The supported file formats are presented in the wiki-page about [supported files](https://github.com/Kundestyrt-ReiseNavet/integration-tool-frontend/wiki/Supported-files). Choose semantic relations (at least one has to be chosen) to decide what the results should include. When files are uploaded and semantic relation is chosen the button "Compute alignment" can be pressed.

An error will occur either if something is filled out wrong, of if the back-end crashes. 
![Figur 2: Error message](https://i.imgur.com/NIuSo9G.png)
Figur 2: Error message

When waiting for the result, the estimated time left is shown. This is calculated based on the the filesize of the files uploaded. 
![Figur 3: Loading screen](https://i.imgur.com/nzcX7CN.png)
Figur 3: Loading page

![Figur 4: Result page](https://i.imgur.com/ERoROPI.png)
Figur 4: Result page

When the result is computed a table with the alignments is shown. The results can be downloaded as a .JSON file. A new allignment can be done by pressing the "Compute new alignment"-button. This will take the user back to the front page, and delete all results. 

![Figur 5: Result in table-format](https://i.imgur.com/1UNNjhA.png)
Figur 5: Result in table-format

![Figur 6: Possibility to go back to front page](https://i.imgur.com/6AQBy4C.png)
Figur 6: Pop up shown if "Compute new alignment"-button is pressed