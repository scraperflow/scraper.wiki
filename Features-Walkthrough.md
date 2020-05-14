### Taskflow Specification

A taskflow can be written in both JSON (file ending `.jf`) and YML (file ending `.yf`).

```yml
name: helloworld
# entry: start
# globalNodeConfigurations:
graphs:
  start:
    - type: EchoNode
      log: "Hello world!"


```
Mandatory:

* `name`: Identifier for the taskflow specification
* `graphs`: A map where keys are identifiers a single graph. Values are lists of nodes.


Optional:

* `entry`: Which graph is going to be used for the first entry task on startup. Default value is `start`.
* `globalNodeConfigurations`: Used to configure multiple nodes at once. Local node configuration has precedence over global node configuration. Default is no global node configurations. See the [Global Node Configuration](#global-node-configuration) section.


***

### Node Configuration

Each node in a graph can be configured depending on its implementation.
The documentation for each configuration of the core and dev Scraper nodes can be found [here](https://docs.scraper.server1.link). The documentation (for your own nodes) can be generated, for more information see the [Generating Node Documentation](Generating-Node-Documentation) section of the developer guide.

Example: `EchoNode` creating a static output at key `obj`



***

### Global Node Configuration
