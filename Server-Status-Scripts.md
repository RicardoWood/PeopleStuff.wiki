# Server Status Scripts  
Using PowerShell scripts you can report on various aspects of a PeopleSoft installation. These are snippets of scripts that I've created, hopefully you'll find something useful...  

These scripts were built and tested running on a Windows Server 2012R2, interrogating other 2012R2 servers. Formatting is provided using the w3schools.com [w3.css](https://www.w3schools.com/w3css/default.asp) CSS framework.  

To start defined the html variables used to format the html page:  

`$htmlHead = "<!DOCTYPE html><html><title>Server Check</title><meta name='viewport' content='width=device-width, initial-scale=1'><link rel='stylesheet' href='https://www.w3schools.com/w3css/4/w3.css'><body class='w3-margin-bottom'>"`  
`$htmlFoot = "</body></html>"`  
`$tablePre = "<table class='w3-table-all w3-margin-bottom'>"`  
`$tablePost = "</table>"`  
`$cardPre = "<div class='w3-card-8 w3-margin-top w3-margin-left' style='width:80%'>"`  
`$cardPost = "</div>"`  
`$sectionPre = "<header class='w3-container w3-lime'>"`  
`$sectionPost = "</header>"`  
`$headerPre = "<header class='w3-container'>"`  
`$headerPost = "</header>"`  
`$detailPre = "<div class='w3-container'>"`  
`$detailPost = "</div>"`  

TBC...