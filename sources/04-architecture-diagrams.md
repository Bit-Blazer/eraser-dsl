# Architecture Diagrams

Visualize cloud infrastructure represented as **nodes**, **groups**, and **connections**. Diagrams are created using simple [syntax](#architecture-diagram-syntax).

![2318](assets/images/e9dd0d6-Frame_22_1-7041d0364b.png "Frame 22 (1).png")

Open above diagram in [Eraser](http://app.tryeraser.com).

See examples:

- [AWS Diagram](#aws-diagram)
- [Google Cloud diagram](#google-cloud-diagram)
- [Azure diagram](#azure-diagram)
- [Data ETL pipeline](#data-etl-pipeline)

## Architecture diagram examples

Here are some examples of diagrams you can create.

## AWS Diagram

Open in [Eraser](https://app.tryeraser.com/workspace/P0SBnRRbaaY5jriC08ht) to duplicate.

```
// Define groups and nodes
API gateway [icon: aws-api-gateway]
Lambda [icon: aws-lambda]
S3 [icon: aws-simple-storage-service]
VPC Subnet {
  Main Server {
    Server [icon: aws-ec2]
    Data [icon: aws-rds]
  }
  Queue [icon: aws-auto-scaling]
  Compute Nodes {
    Worker1 [icon: aws-ec2]
    Worker2 [icon: aws-ec2]
    Worker3 [icon: aws-ec2]
  }
}
Analytics [icon: aws-redshift]

// Define connections
API gateway > Lambda > Server > Data
Server > Queue
Queue > Worker1, Worker2, Worker3
S3 < Data
Compute Nodes > Analytics
```

![](assets/images/4d5014b-image-1226d643b2.png)

## Google Cloud Diagram

Open in [Eraser](https://app.tryeraser.com/workspace/82E9bu515vWXdKFcB0pT) to duplicate.

```
// Define groups and nodes
Stream [icon: kafka, color: grey]
Ingest {
  Pub/Sub [icon: gcp-pubsub]
  Logging [icon: gcp-cloud-logging]
}
Pipelines {
  Dataflow [icon: gcp-dataflow]
}
Storage [icon: gcp-cloud-storage] {
  Datastore [icon: gcp-datastore]
  Bigtable [icon: gcp-bigtable]
}
Analytics {
  BigQuery [icon: gcp-bigquery]
}
Application [icon: gcp-app-engine] {
  App Engine [icon: gcp-app-engine]
  Container Engine [icon: gcp-container-registry]
  Compute Engine [icon: gcp-compute-engine]
}

// Define connections
Stream > Ingest
Logging > Analytics > Application
Pub/Sub > Pipelines > Storage > Application
```

![](assets/images/8ef3828-image-ca3a1567b8.png)

## Azure Diagram

Open in [Eraser](https://app.tryeraser.com/workspace/Al7GSL3BsaNLZCYxAKhr) to duplicate.

```
// Define groups and nodes
AD tenant [icon: azure-active-directory]
Load Balancers [icon: azure-load-balancers]
Virtual Network [icon: azure-virtual-networks] {
  Web Tier [icon: azure-network-security-groups] {
    vm1 [icon: azure-virtual-machine]
    vm2 [icon: azure-virtual-machine]
    vm3 [icon: azure-virtual-machine]
  }
  Business Tier [icon: azure-network-security-groups] {
    lb2 [icon: azure-load-balancers]
    vm4 [icon: azure-virtual-machine]
    vm5 [icon: azure-virtual-machine]
    vm6 [icon: azure-virtual-machine]
  }
}

// Define connections
AD tenant > Load Balancers
Load Balancers > vm1, vm2, vm3
vm1, vm2, vm3 > lb2 > vm4, vm5, vm6
```

![](assets/images/d94a1a9-image-ce61067032.png)

## Kubernetes Diagram

Open in [Eraser](https://app.tryeraser.com/workspace/xwaopphPFpvg9muNUSh1) to duplicate.

```
// Define groups and nodes
Cloud Provider API [icon: settings]
AWS [icon: aws]
GCP [icon: google-cloud]
Azure [icon: azure]
Control Plane [icon: k8s-control-plane]{
  api [icon: k8s-api]
  sched [icon: k8s-sched]
  ccm [icon: k8s-c-c-m]
  cm [icon: k8s-c-m]
  etcd [icon: k8s-etcd]
}
Node1 [icon: k8s-node] {
  kubelet1 [icon: k8s-kubelet]
  kproxy1 [icon: k8s-k-proxy]
}
Node2 [icon: k8s-node] {
  kubelet2 [icon: k8s-kubelet]
  kproxy2 [icon: k8s-k-proxy]
}
Node3 [icon: k8s-node] {
  kubelet3 [icon: k8s-kubelet]
  kproxy3 [icon: k8s-k-proxy]
}

// Define connections
ccm > Cloud Provider API
Cloud Provider API > AWS, Azure, GCP
api > ccm, sched, etcd, cm
kubelet1, kproxy1, kubelet2, kproxy2, kubelet3, kproxy3 > api
```

![](assets/images/b34ab28-image-2dd9e87e53.png)

## Data ETL Pipeline

Open in [Eraser](https://app.tryeraser.com/workspace/NWCL9U9MTsXsuSaxUqmC) to duplicate.

```
// Define groups and nodes
Input data sources {
  Oracle [icon: oracle]
  Twitter [icon: twitter]
  Facebook [icon: facebook]
}
ETL pipeline [color: silver]{
  User survey data [icon: kafka]
  Data load [icon: aws-s3]
  Data transformation [icon: databricks]
  Data store [icon: snowflake]
}
Data destinations {
  Notification [icon: slack]
  Experimentation [icon: tensorflow]
  BI dashboard [icon: tableau]
}

// Define connections
Oracle, Twitter, Facebook > User survey data
User survey data > Data load > Data transformation > Data store
Data store > Notification, Experimentation, BI dashboard
```

![](assets/images/391f7cc-image-2447632a06.png)

## Architecture diagram syntax

### Nodes

A node is the most basic building block in a cloud architecture diagram.

Node definitions consist of a name followed by an optional set of properties. For example, `compute` is the name of the node below and it has an `icon` property set to `aws-ec2`.

```
compute [icon: aws-ec2]
```

![](assets/images/2211d42-image-ede848dab0.png)

Node names are required to be unique.

Nodes support `icon` and `color` properties.

### Groups

A group is a container that can encapsulate nodes and groups.

Group definitions consist of a name followed by `{ }`. For example, `Main Server` is the name of the group below and it contains `Server` and `Data` nodes.

```
  Main Server {
    Server [icon: aws-ec2]
    Data [icon: aws-rds]
  }
```

![](assets/images/e4e565d-image-17d6bc3728.png)

Group names are required to be unique.

Groups can be nested. In the below example, `VPC Subnet` group contains `Main Server group`.

```
VPC Subnet {
  Main Server {
    Server [icon: aws-ec2]
    Data [icon: aws-rds]
  }
}
```

![](assets/images/71f3972-image-e144608956.png)

Groups support `icon` and `color` properties.

### Properties

Properties are key-value pairs enclosed in `[ ]` brackets that can be appended to definitions of nodes and groups. Properties are optional.

It is possible to set multiple properties like shown below:

```
  Main Server [icon: aws-ec2, color: blue] {
    Server [icon: aws-ec2]
    Data [icon: aws-rds]
  }
```

![](assets/images/757ac9f-image-abc24b2c3a.png)

Here are the properties that are allowed:

| Property    | Description               | Value                                                                                                                                                                                                                                            | Default value         |
| :---------- | :------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------- |
| `icon`      | Attached icons            | Icon names (e.g. `aws-ec2`). See [Icons](07-icons.md) page for full list.                                                                                                                                                                        |                       |
| `color`     | Stroke and fill color     | Color name (e.g. `blue`) or hex code (e.g. `"#000000"`- note the quote marks for hex codes)                                                                                                                                                      |                       |
| `label`     | Text label                | Any string. Enclose in double quotes (e.g. `"Main Server"`) if containing a space. Allows multiple nodes and groups to have the same `label`.                                                                                                    | Name of node or group |
| `link`      | Internal or external link | A fully fledged URL. Enclose in double quotes (e.g. "[https://my-internal-docs.io/api-docs](https://my-internal-docs.io/api-docs)". Supports the full gamut of external links and Eraser-specific links: diagrams, headers, and files in Eraser. |                       |
| `colorMode` | Fill color lightness      | `pastel`, `bold`, `outline`                                                                                                                                                                                                                      | `pastel`              |
| `styleMode` | Embellishments            | `shadow`, `plain`, `watercolor`                                                                                                                                                                                                                  | `shadow`              |
| `typeface`  | Text typeface             | `rough`, `clean`, `mono`                                                                                                                                                                                                                         | `rough`               |

Here are the lists of icon names:

- [AWS Icons](07-icons.md#aws-icons)
- [Google Cloud Icons](07-icons.md#google-cloud-icons)
- [Azure Icons](07-icons.md#azure-icons)
- [Tech Logos](07-icons.md#tech-logos)
- [General Icons](07-icons.md#general-icons)

The `label` property is useful if you want the node's (or group's) label and name to be distinct. By default, the `label` is set as the node name. But because node names are required to be distinct, you will need to use the `label` property if you have two nodes with the exact same label.

```
// Names need to be distinct, but labels can overlap
Server_A [label: server]
Server_B [label: server]
```

Refer to [Styling](08-styling.md) for more details and examples on the `colorMode`, `styleMode`, and `typeface` properties.

It is possible to set multiple properties by separating them using `,` like shown below:

```
Server [icon: server, typeface: mono]
```

### Connections

Connections represent relationships between nodes and groups. They can be created between nodes, between groups, and between nodes and groups.

Here is an example of a connection between two nodes:

```
Compute > Storage
```

![](assets/images/439a719-image-6a0cf028b3.png)

Here are the types of connectors:

| Connector                                                                       | Syntax | Description          |
| :------------------------------------------------------------------------------ | :----- | :------------------- |
| ![](assets/images/images-2Fdocumentation-2Fleft-to-right-arrow-513495861d.svg)  | `>`    | Left-to-right arrow  |
| ![](assets/images/images-2Fdocumentation-2Fright-to-left-arrow-76e60545da.svg)  | `<`    | Right-to-left arrow  |
| ![](assets/images/images-2Fdocumentation-2Fbi-directional-arrow-04ce406779.svg) | `<>`   | Bi-directional arrow |
| ![](assets/images/images-2Fdocumentation-2Fline-6bed582ff5.svg)                 | `-`    | Line                 |
| ![](assets/images/images-2Fdocumentation-2Fdotted-line-bf289e4dad.svg)          | `--`   | Dotted line          |
| ![](assets/images/images-2Fdocumentation-2Fdotted-arrow-bf42cb34e8.svg)         | `-->`  | Dotted arrow         |

It is possible to add a label to a connection. Here is an example:

```
Storage > Server: Cache Hit
```

![](assets/images/d547532-Connection_labels-ee1534348e.png)

It is possible to create one-to-many connections in a single statement instead of creating separate one-to-one connections. Here is an example:

```
Server > Worker1, Worker2, Worker3
```

![](assets/images/cb51434-image-4d597bdfe2.png)

If a connection statement contains a name that has not been previously defined as a node or a group, a blank node with that name will be created.

Here are the properties that are allowed on connections (lines):

| Property | Description | Example                                                                            |
| :------- | :---------- | :--------------------------------------------------------------------------------- |
| `color`  | Line color  | `Storage > Server: Cache Hit [color: green]`<br>`Storage > Server: [color: green]` |

### Icons

Here's a [list of all the icons you can use with diagram-as-code](07-icons.md).

### Escape string

Certain characters are not allowed in node and group names because they are reserved. You can use these characters, you can wrap the entire node or group name in quotes `" "`.

```
User > "https://localhost:8080": GET
```

### Direction

The direction of the cloud architecture diagram can be changed using the `direction` statement. Allowed directions are:

- `direction down`
- `direction up`
- `direction right` (default)
- `direction left`

The direction statement can be placed anywhere in the code like this:

```
direction down
```

### Styling

Styles can be applied at the diagram level. Below is an overview of the options and syntax. Refer to [Styling](08-styling.md) for more details and examples.

| Property    | Values                          | Default value | Syntax example     |
| :---------- | :------------------------------ | :------------ | :----------------- |
| `colorMode` | `pastel`, `bold`, `outline`     | `pastel`      | `colorMode bold`   |
| `styleMode` | `shadow`, `plain`, `watercolor` | `shadow`      | `styleMode shadow` |
| `typeface`  | `rough`, `clean`, `mono`        | `rough`       | `typeface clean`   |

### Legends

Legends map a swatch (connection, icon, shape, or color) to a label. Swatches are not tied to actual elements in the diagram.

```
 legend {
    [connection: -->, label: Async]
    [color: red, label: Error]
    [icon: aws-lambda, label: Lambda]
    [shape: diamond, label: Decision]
  }
```

### Legend properties

| Property | Description                          | Value                                       | Default Value |
| :------- | :----------------------------------- | :------------------------------------------ | :------------ |
| position | Position of the legend on the canvas | Position names (e.g. `top-left` or `right`) | `top-right`   |

```
  legend [position: bottom-left] {
    [color: red, label: Error]
  }
```

Here is the list of positions:

`top-left`, `top-right` (default), `bottom-left`, `bottom-right`, `top`, `bottom`, `left`, `right`

### Legend item properties

Each legend item is enclosed in `[ ]` and must include a `label` and at least one swatch property.

| Property   | Description       | Value                                                         |
| :--------- | :---------------- | :------------------------------------------------------------ |
| label      | Text label        | Any string. Enclose in double quotes if containing a space.   |
| connection | Connection swatch | Connection types (e.g. `-->` or `<>`). See Connections above. |
| color      | Color swatch      | Color name (e.g. `blue`) or hex code (e.g. `"#000000"`)       |
| icon       | Icon swatch       | Icon names (e.g. `aws-ec2`). See Icons page for full list.    |
| shape      | Shape swatch      | Shape names (e.g. `diamond` or `oval`).                       |

`color` can be combined with `connection` or `shape`. Other swatch types are mutually exclusive.

```
legend {
    [connection: -->, color: orange, label: Async backup]
    [shape: rectangle, color: blue, label: Active]
}
```
