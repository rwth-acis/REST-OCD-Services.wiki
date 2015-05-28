# Introduction
This tutorial will give you a brief explanation about how to handle the OCD Service. It explains a few basic requests for e.g. uploading a graph, retrieving the saved graphs, creating a cover from a graph, ...

However this is only a fraction of what the service actually allows and for some of the requests presented here there exist also further optional parameters. Other functionalities include for instance the execution of metrics to determine the quality of the calculated covers or the computation of benchmark graphs and covers for the generation of standardized testing data. For a complete overview over the Service API you should refer to the OCD Service's Swagger documentation (or the source code).

# Graphs

## Import

`POST graphs?name=myGraph;creationType=UNDEFINED;inputFormat=UNWEIGHTED_EDGE_LIST;doMakeUndirected=FALSE`

Imports a graph. The data describing the graph is sent in the request body in accordance with the input format.

Optional parameters are:
+ _name_: Any arbitrary String to name the graph. Defaults to _unnamed_.
+ _creationType_: Meta information desrcibing based on what the graph was created. Allowed values are _REAL_WORLD_ (based on real world data), NEWMAN (based on the Newman Benchmark Model), LFR (based on the LFR Benchmark Model) and _UNDEFINED_. Defaults to _UNDEFINED_.
+ _inputFormat_: The name of the graph input format. Allowed values are _GRAPH_ML_, _WEIGHTED_EDGE_LIST_, _UNWEIGHTED_EDGE_LIST_, _NODE_WEIGHTED_EDGE_LIST_ and _GML_. Note that only some of these format allow to pass edge weights. Defaults to _GRAHP_ML_.
+ _doMakeUndirected_: Optional query parameter. Defines whether directed edges shall be turned into undirected edges (TRUE) or not (FALSE). Defaults to _FALSE_


# Covers