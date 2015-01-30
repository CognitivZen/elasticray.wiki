## Prerequisites
* Java 1.7
* Liferay 6.1 CE / Liferay 6.2 CE & EE
* Elasticsearch 1.4.0

## Deploying the plugin

### Quick steps
* Ensure Liferay 6.1 CE / Liferay 6.2 CE & EE and Java 1.7 software is installed in your machine.
* Install Elasticsearch 1.4.0 (http://www.elasticsearch.org/downloads/1-4-0/)
* Configure Elasticsearch server in the Liferay (modify portal-ext.properties)
* Remove solr-web plugin if deployed.
* Copy the [elasticray plugin war file](https://github.com/R-Knowsys/elasticray/releases/download/v1.2/elasticray-web-1.2.0.0.war) to deploy directory of Liferay.

[Detailed Steps Here](https://github.com/R-Knowsys/elasticray/wiki/Quick-Install)


## Verifying Installations

* Place the search portlet in home page and click on 'search' based on keyword 'liferay'.
* Set the logs for the package "com.rknowsys.portal.search.elastic" in DEBUG mode
* You will find the search results in browser and in console you will find following lines showing elasticsearch.

05:13:32,450 DEBUG [http-bio-8080-exec-10][ElasticsearchIndexSearcher:63] Query String {__ "query_string" : {__ "query" : "+(+(companyId:10157) +((+(entryClassName:com.liferay.portal.model.User) +(status:0)) (+(entryClassName:com.liferay.portlet.bookmarks.model.BookmarksEntry) +(status:0)) (+(entryClassName:com.liferay.portlet.bookmarks.model.BookmarksFolder) +(status:0)) (+(entryClassName:com.liferay.portlet.blogs.model.BlogsEntry) +(status:0)) (+(entryClassName:com.liferay.portlet.documentlibrary.model.DLFileEntry) +(status:0) +(hidden:false)) (+ ...... __} [Sanitized]
