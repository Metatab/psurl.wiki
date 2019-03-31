PSURLS are URLs that include protocol information to aid applications in understanding how to open and use the resource the URL references. Additional considerations of PSURLs include: 

* Specifying the protocols or applications required to open or use a URL, such as a URL that points to a web API. 
* Overriding the extensions used to identify file formats such as a file 'file.txt' that actually contains CSV formatted data. 
* Locating a single file within a ZIP archive, or a single worksheet in an Excel file. 

# URL Resolution

The goal of using a PSURL is to open the file and extract information. The steps in this extraction may include: 

* Rewrite: Transform a custom URL format to a more traditional format.
* Fetch: Download a remote resource to local file. 
* Extract: Extract a single part form a larger file, such as a single file from an archive. 




# Subclasses

* CustomUrl: A Url that has a custom, non standard scheme, such as 'socrata+http://chhs.data.ca.gov/api/views/tthg-z4mf' or 'census://2015/5/CA/140/B17001'. Custom URLS must be resolved to a traditional URLs. 
* WebUrl: A URL that references a web resource, with an 'http' or 'ftp' scheme. 
* LocalUrl: a URL without a scheme or a netloc, implying a local file
* LocalArchiveUrl: A type of URL that references an archive, such as a ZIP File

URL Resolution operations transform between these subclasses: 

* Rewrite: CustomURL -> (WebUrl, LocalUrl), WebUrl->WebUrl, LocalUrl->LocalUrl
* Fetch: WebUrl->LocalUrl, LocalUrl->localUrl
* Extract: LocalArchiveUrl->LocalUrl, LocalUrl->LocalUrl

The Fetch operation will download and cache a file. The Extract operation with extract and cache a file. 



# Context Arguments

There is a special set of parameters that PSURLs carry:

* Fetch Protocol: the scheme for downloading the URL. This is important for Web API urls. 
* Use Protocol: the scheme for using the URL, such as for opening and using shapefiles. 
* Resource File:
* Resource Format: Overrides the interpretation of the extension of the downloaded file
* Target File: 
* Target Format: Overrides the interpretation of the extension of a file within an archive. 

Other url subtypes may add other parameters. For instance, Excel URLs has a ``ws`` parameter to identify which worksheet to use. 

Rewrite operations may move or re-order arguments. For instance, rewriting an Excel URL may move the ``ws`` parameter to the fragment path. 
