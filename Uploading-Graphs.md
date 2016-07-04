# Introduction
OCD service supports structural and content based algorithms. This document will explain how to upload data sets(for content based algorithms) via the `POST /ocd/graphs` method and what should be the mandatory attributes for the data sets. The OCD service supports XML data of StackExchange and plain text files of OSS or URCH. This document will also illustrate how the data sets should be arranged. In the last section of this page, a new way for uploading big graphs is introduced.

For input data sets data can be either XML file or plain text file.

# XML Data

### For xml data the following parameters are mandatory for the post request:

* _inputFormat_: XML (The value XML will select the _XMLGraphInputAdapter_ to parse the xml data)
* _startDate_: 2004-01-01 (Starting date from which the data rows are considered)
* _endDate_: 2004-01-01 (Ending date till which the data rows are considered)
* _indexPath_: C:\indexes (set the index directory for faster computation)
* _filePath_: ocd/test/input/stackexAcademia.xml (The path of the xml file)

### Sending post request via swagger ui:

To send the post request to create a graph from XML, first follow the steps which are explained in [Running the OCD Service](https://github.com/rwth-acis/REST-OCD-Services/wiki/Running-the-OCD-Service). After that, go to the [Swagger UI Demo](http://petstore.swagger.io/). Then type http://localhost:8080/swagger.json in the text box of Swagger UI and click Explore. Finally, all the RESTful APIs can be accessed via swagger. For Better understanding please follow the screenshots.

![](https://cloud.githubusercontent.com/assets/2042835/13848636/f97f8ae4-ec52-11e5-82af-51ddc97cdeda.png)

After that, go to the `POST /ocd/graphs` and follow the screenshots.

![](https://cloud.githubusercontent.com/assets/2042835/13847956/024a77fe-ec50-11e5-99cd-9e0542efe497.png)

After sending the post request, we get the created graphId as the response.

![](https://cloud.githubusercontent.com/assets/2042835/13847955/0249cb24-ec50-11e5-81f1-a2b6ffd09313.png)

### Structure of xml data
The _XMLGraphInputAdapter_ will parse the xml data in a specific format. If the data is not arranged as it should be, the service won’t work. The xml data rows should have those mandatory attributes,

**Id**    **ParentId**    **CreationDate**    **Body**    **OwnerUserId**/**OwnerDisplayName**

Here,
* _Id_: The id of the post.
* _ParentId_: If the post is the reply of another post.
* _CreationDate_: This is the creation date of the post.
* _Body_: It is the main post of message of the post.
* _OwnerUserId_: The user id who creates this post. If this attribute is not available OwnerDisplayName will be considered.
* _OwnerDisplayName_: The display name of the user who creates this post.

_N.B._: Id and ParentId are mandatory for the structural method and creates eagles between nodes. Like someone asks a question inside another post. So the child post has its own id and also the parent post id. So the post node creates node with the parent node. To get an example of XML data which is supported by OCD service follow this file [stackexAcademia.xml](https://raw.githubusercontent.com/wiki/rwth-acis/REST-OCD-Services/demo/stackexAcademia.xml).

# Text data
### For text files the following parameters are mandatory for the post request:

* _inputFormat_: NODE_CONTENT_EDGE_LIST (The value NODE_CONTENT_EDGE_LIST will select NodeContentEdgeListGraphInputAdapter to parse plain text file)
* _startDate_: 2004-01-01 (Starting date from which the data rows are considered)
* _endDate_: 2004-01-01 (Ending date till which the data rows are considered)
* _indexPath_: C:\indexes (set the index directory for faster computation)
* _body_: (This field will have the all text of the text file)

### Sending post request via swagger ui:

To send the post request to create a graph from XML, first follow the steps which are explained in [Running the OCD Service](https://github.com/rwth-acis/REST-OCD-Services/wiki/Running-the-OCD-Service). After that, go to the [Swagger UI Demo](http://petstore.swagger.io/). Then type http://localhost:8080/swagger.json in the text box of Swagger UI and click Explore. Finally, all the RESTful APIs can be accessed via swagger. For Better understanding please follow the screenshots.


![](https://cloud.githubusercontent.com/assets/2042835/13848636/f97f8ae4-ec52-11e5-82af-51ddc97cdeda.png)

After that, go to the `POST /ocd/graphs` and follow the screenshots.

![](https://cloud.githubusercontent.com/assets/2042835/13847953/021d59f4-ec50-11e5-9681-bed4d36f3189.png)

After sending the post request, we get the created graphId as the response.

![](https://cloud.githubusercontent.com/assets/2042835/13847954/0237fafc-ec50-11e5-8c07-7d83c74ad5ba.png)

### Structure of text data
The _NodeContentEdgeListGraphInputAdapter _will parse the text file in a specific format. If the data is not arranged as it should be, the service won’t work. The text data rows should have those mandatory attributes:

**SENT_BY**	**REPLIES_TO**	**CONTENT**	**DATE**
* _SENT_BY_: It is the id of the user who write the post
* _REPLIES_TO_: This is the id of the user in which post a user replies to
* _CONTENT_: The main message of the post.
* _DATE_: Creation date of the post.

_N.B._: The 1st line of the text file should be the headers of the column. If there is no line break between lines that would be ok and if there is line break that would also alright. To get example of text data which is supported by OCD service follow these files: [JMOL.txt](https://raw.githubusercontent.com/wiki/rwth-acis/REST-OCD-Services/demo/JMOL.txt), [BioJava.txt](https://raw.githubusercontent.com/wiki/rwth-acis/REST-OCD-Services/demo/BioJava.txt), [PGSQL_200.txt](https://raw.githubusercontent.com/wiki/rwth-acis/REST-OCD-Services/demo/PGSQL_200.txt). There are also another text files [UrchTest.txt](https://raw.githubusercontent.com/wiki/rwth-acis/REST-OCD-Services/demo/UrchTest.txt) and [URCH_POSTS.txt](https://raw.githubusercontent.com/wiki/rwth-acis/REST-OCD-Services/demo/URCH_POSTS.txt). But for those two files the attribute CREATION_TIMESTAMP should be changed to DATE.

# Big Graph
### Store: 

The API `POST ocd/storegraph` can be used to store big graph step by step.

Parameters:
* _name_: Name of the graph.
* _body_: The content of the graph which will append with the previous content.
For example, a graph of 360000 lines could be divided into any number of lines. For instance, that graph is divided into 36 parts and each part contains 10000 lines. Now, those parts could be sent step by step. Initially, the name and the content of the first part should send to the 'ocd/storegraph' API. For rest of the parts, the name should be same and the content should be the text of corresponding the pats.

### Process(Save in database): 

The API `POST /ocd/processgraph` can be used to insert the stored graph into the database. The processgraph API is same as uploading graph methods as described before in [this](https://github.com/rwth-acis/REST-OCD-Services/wiki/Integration-Tutorial#upload) page. But the graph name should be same as the name by which the graph was stored. And there is no _body_ parameter of the request. After sending this request, A graph id will be generated.