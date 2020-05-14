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
* `globalNodeConfigurations`: Used to configure multiple nodes at once. Local node configuration has precedence over global node configuration. Default is no global node configurations. See the [global node configuration section](#global-node-configuration).



***

### Global Node Configuration
