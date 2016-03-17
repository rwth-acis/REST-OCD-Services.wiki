This document will explain briefly how to upload data sets via the `POST /ocd/graphs` method and what should be the mandatory attributes for the data sets.

For input data sets data can be either xml file or plain text file.

## XML Data

### For xml data the following parameters are mandatory for the post request:

* _inputFormat_: XML (The value XML will select the XMLGraphInputAdapter to parse the xml data)
* _startDate_: 2004-01-01 (Starting date from which the data rows are considered)
* _endDate_: 2004-01-01 (Ending date till which the data rows are considered)
* _indexPath_: C:\indexes (set the index directory for faster computation)
* _filePath_: ocd/test/input/stackexAcademia.xml (The path of the xml file)

### Sending post request via swagger ui:

To send the post request to create graph from xml, first follow the steps which are explained in [Running the OCD Service](https://github.com/rwth-acis/REST-OCD-Services/wiki/Running-the-OCD-Service). After that, go to the [Sagger UI Demo](http://petstore.swagger.io/). Then type http://localhost:8080/swagger.json in the txt box of Swagger UI and click Explore. Finally all the RESTful apis can be accessed via sagger. For Better understanding please follow the screenshots.

![](https://cloud.githubusercontent.com/assets/2042835/13848636/f97f8ae4-ec52-11e5-82af-51ddc97cdeda.png)

After that, go to the `POST /ocd/graphs` and follow the screenshots.

![](https://cloud.githubusercontent.com/assets/2042835/13847956/024a77fe-ec50-11e5-99cd-9e0542efe497.png)

After sending the post request, we get the created graphId as the response.

![](https://cloud.githubusercontent.com/assets/2042835/13847955/0249cb24-ec50-11e5-81f1-a2b6ffd09313.png)

The XMLGraphInputAdapter will parse the xml data in a specific format. If the data is not arranged as it should be, the service won’t work. The xml data rows should have those mandatory attributes,

**Id**    **ParentId**    **CreationDate**    **Body**    **OwnerUserId**/**OwnerDisplayName**

Here,
* _Id_: The id of the post.
* _ParentId_: If the post is the reply of another post.
* _CreationDate_: This is the ccreation date of the post.
* _Body_: It is the main post of message of the post.
* _OwnerUserId_: The user id who creates this post. If this attribute is not available OwnerDisplayName will be considered.
* _OwnerDisplayName_: The display name of the user who creates this post.

_N.B._: Id and ParentId is mandatory for structural method and creates eagles between nodes. Like someone ask question inside another post. So the child post has its own id and also the parent post id. So the post node creates node with the parent node. To get an example of xml data which is supported by OCD service follow this file [stackexAcademia.xml](https://raw.githubusercontent.com/rwth-acis/REST-OCD-Services/master/ocd/test/input/stackexAcademia.xml).

