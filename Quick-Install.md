## Step 1 (Install Elasticsearch server).
1. Download the Elasticsearch 1.4.0 version from here:http://www.elasticsearch.org/download/
1. Based on the OS, you can use the corresponding file. For windows get the zip file and unzip to a folder say ES_INSTALL_DIR
1. Double click elasticsearch.bat (if in windows) from ES_INSTALL_DIR/bin

## Step 2 (Configuring Elasticsearch server in the Liferay)
Add the following lines to the portal-ext.properties file which point to the correct ip address and port of Elasticsearch server. If you want a cluster of Elastic search server addresses you can have comma separated list(since v1.3). The index name also can be specified(since v1.3)   
elasticsearch.serverIP=127.0.0.1   
elasticsearch.portNumber=9300  
elasticsearch.cluster.name=elasticsearch   
elasticsearch.index.name=liferay_es   

## Step 3
If you have an existing solr-web plugin deployed, please undeploy it.

## Step 4 (Deploy the plugin)
Copy the elasticray plugin war file [v1.1](https://github.com/R-Knowsys/elasticray/releases/download/v1.1/elasticray-web-1.1.0.0.war) or [v1.0](https://github.com/R-Knowsys/elasticray/releases/download/v1.0/elasticsearch-web-1.0.0.0.war) to deploy directory of Liferay.

## Step 5
Once the installation is done, do a "Reindex all search indexes" from control panel -> Server Administration


## Verifying Installations

1. Place the search portlet in home page and click on 'search' based on keyword 'liferay'.
1. Set the logs in DEBUG mode
1. You will find the search results in browser and in console you will find following lines showing elasticsearch.

`05:13:32,450 DEBUG [http-bio-8080-exec-10][ElasticsearchIndexSearcher:63] Query String {__ "query_string" : {__ "query" : "+(+(companyId:10157) +((+(entryClassName:com.liferay.portal.model.User) +(status:0)) (+(entryClassName:com.liferay.portlet.bookmarks.model.BookmarksEntry) +(status:0)) (+(entryClassName:com.liferay.portlet.bookmarks.model.BookmarksFolder) +(status:0)) (+(entryClassName:com.liferay.portlet.blogs.model.BlogsEntry) +(status:0)) (+(entryClassName:com.liferay.portlet.documentlibrary.model.DLFileEntry) +(status:0) +(hidden:false)) (+ ...... __} [Sanitized]`