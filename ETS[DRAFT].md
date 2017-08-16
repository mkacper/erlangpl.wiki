## Introduction

The ETS plugin allows users to analyse ETS performance from different perspectives. The plugin delivers 3 views which can be seen as layers through which you can look at the ETS tables. The idea is simple — if you want to trace a problem related to an ETS table, you start from the top-level view (the most general one) and go down through the subsequent layers (views) until you reach the one that will help you identify the source of the problem you are looking for. The scheme of the views looks as follows: cluster view (shows all the nodes in a cluster) -> node view (shows all ETS tables on a node) -> ETS details (shows more detailed information).

## Getting started

### Important information

The ETS plugin with all the functionalities implemented was released in the [`erlangpl 0.9.0`](https://github.com/erlanglab/erlangpl/releases/tag/0.9.0).

Keep in mind the `ETS node view` and `ETS details view` relay on Erlang tracing techniques. Because of that, `erlangpl` could go down if connects to a system under heavy load.

### Running step by step

1. Run the erlangpl (follow these [steps](https://github.com/erlanglab/erlangpl#quick-start-guide))
2. Go to web UI http://localhost:37575
3. Choose the ETS icon from the sidebar on the left
![choose ETS](https://image.ibb.co/jCYrwa/choose_ets.png)

### ETS cluster view

When you click on the ETS icon mentioned in the previous section you will see the `ETS cluster view`.
![ETS cluster view](https://image.ibb.co/gmZ6wa/ets_cluster.png)
The view shows all the nodes from the cluster. Eeach node is represented by a circle. There are information on the node representation about the number of the ETS tables present on a node and allocated memory usage for the tables.

### ETS node view

The view will appear when you click on a node (dosen't matter which one) in the `ETS cluster view`. 
![ETS node view](https://image.ibb.co/iZaeGa/ets_cluster_screencast.gif)

`ETS node view` shows a table in which every single row presents information about one ETS table from the clicked node. It is possible to choose which columns of the table are visible and sort columns which hold numerical values.
![ETS node view](https://image.ibb.co/e1tKzv/ets_node_screencast.gif)

### ETS details view

This view will appear when you double click on a particular row in the `ETS node view` table.
![ETS details](https://image.ibb.co/foQDsF/ets_details_screencast.gif)

It takes some time for the Vizceral to render a graph. The graph is very similar to the one in the Traffic view section. The view visualises an ETS table (the big circle) and the processes (the small circles) which are trying to write to or read from it. There are information on the table representation how many insert/reads a particular table has to handle. The pie chart on the edge of a "table" shows the inserts to inserts + lookups ratio.

You can also see the traffic from a process' perspective.
![ETS details](https://image.ibb.co/mPRKXF/ets_details_screencast2.gif)