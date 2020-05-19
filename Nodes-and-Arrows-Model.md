The nodes and arrows model is based on the [thesis](https://git.server1.link/akp/master-thesis/blob/master/opsem.pdf).

# Flows

We call an execution a flow. 
Each flow consists of multiple work steps. 
Each work step receives data from previous steps, processes it, and passes the result data on to following steps.
We call a work step a node.
A flow consists of one or more nodes which are connected by data flows.


A flow graph (FG) consists of nodes and arrows. 
There are two types of arrows, indicated by solid (`dependent`) and dashed (`dispatched`) arrows. 
A crossed arrow represents a variable number of arrows, 0 or more.


### Dependent Arrows

The final result (`F1`) of a flow connected by dependent arrows depends on all previously executed nodes that are connected by solid arrows. 


![image](https://user-images.githubusercontent.com/38429047/82327004-01c99900-99de-11ea-99e3-9df6f633ee02.png)

A `ForkJoin` node can be implemented only using dependent arrows.
The flows which result in output data `F2` and `F3` are created. 
In contrast to the dispatch node, the output data of the `ForkJoin` node depends on `F2` and `F3`.
This is visualized by nesting the yellow and green flows inside the blue one.
Still, dispatched flows are independent of the flow they are created in.
The processing order of the dependent arrows is not specified in the graph, it is implementation specific.
The labels indicate the usage.


![image](https://user-images.githubusercontent.com/38429047/82327396-a055fa00-99de-11ea-90ce-9dd6d117ba26.png)



### Dispatched Arrows

Dashed arrows indicate creation of new flows, which have their own final result data.

![image](https://user-images.githubusercontent.com/38429047/82327114-34739180-99de-11ea-870c-25621a922a6c.png)



### Crossed Arrows

Crossed arrows can be used to indicate data parallelism.
A node could implement the data-parallelism concept `Map` with crossed arrows. 
The map node implementation creates multiple (crossed arrow) dispatched (dashed arrow) flows depending on `Fi`. Since the node creates dispatched flows, the node continues immediately and `F1` does not depend on any of the created flows.

![image](https://user-images.githubusercontent.com/38429047/82327875-5a4d6600-99df-11ea-8345-220169f607dd.png)


Alternatively, `MapJoin` can be implemented with crossed dispatched arrows.

![image](https://user-images.githubusercontent.com/38429047/82328057-a8fb0000-99df-11ea-8026-4cdf9ec7b91c.png)



### Node in Multiple Flows

A node can be part of multiple flows at the same time. 
As long as all nodes which participate in multiple flows are stateless, 
the flows do not interfere with each other and `F1` and `F2` are independent. 
Stateful nodes are not prohibited by the model. 
However, they should be used with care because they could introduce side effects. 

![image](https://user-images.githubusercontent.com/38429047/82327651-02aefa80-99df-11ea-8e42-302df9ea63d2.png)


# Implementation Decisions

What data flows along the arrows, how to handle multiple `dependent` arrows, and how to handle `crossed` arrows is up to implementation of the nodes and the framework.

`Scraper` handles `crossed` arrows as new concurrent threads.



# Example Flow Graph

The core framework is able to generate flow graphs to visualize the specification via the nodes and arrows model.

`root.yf`:
```
name: root
imports:
  child.yf:
graphs:
  start:
    - { type: EchoNode, log: "Starting taskflow"}
    - { type: PipeNode, pipeTargets: [arg1, root.arg2.0] }
    - { type: EchoNode, log: "Finished: {arg1} {arg2}!"}

  arg1:
    - { type: EchoNode, puts: {elements: ["1","2","4","5","6"]} }
    - { type: MapNode, list: "{elements}", mapTarget: child.api, putElement: a }
    - { type: EchoNode, puts: {arg1: hello}}

  arg2:
    - { type: EchoNode }
    - { type: EchoNode, puts: {elements: ["wo", "rl", "d"]} }
    - { type: MapNode, list: "{elements}", mapTarget: child.api, putElement: a }
    - { type: EchoNode, puts: {arg2: "{{elements}}[0]"} }
```


`child.yf`:
```
name: child
graphs:
  # API
  # a :: String
  api:
    - { type: EchoNode, log: "Got input {a}"}
```

Executing `cfg` will yield (e.g.  `docker run -v "$PWD":/rt/ --rm albsch/scraper:latest root.yf cfg exit`)

![out](https://user-images.githubusercontent.com/38429047/82330297-f167ed00-99e2-11ea-8154-2949b588f95c.png)

Currently, crossed arrows are depicted as `red` arrows in the flow graph generator.