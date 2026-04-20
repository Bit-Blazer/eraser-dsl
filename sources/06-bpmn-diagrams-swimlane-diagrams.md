# BPMN Diagrams (Swimlane Diagrams)

Visualize your business processes represented as **pools**, **lanes**, and **flow objects** such as **tasks**, **events**, and **gateways**. Diagrams are created using simple [syntax](#bpmn-diagram-syntax).

![](assets/images/7b0141e21a71e66d206c92716aa69ce4d6278e8ea0acef54302d4ffd94325b9e-image-54856ea2fe.png)

## BPMN diagram examples

Here are some examples of BPMN diagrams you can create.

## Expense Submission and Approval Flow

```
title Expense Submission and Approval Flow

User [color: lightblue] {
  Login [icon: log-in]
  Access confirmed [type: event, icon: check-circle]
  Start new expense report [icon: file-plus]
  Upload receipts [icon: upload]
  Reimbursed [type: event, icon: dollar-sign]
  User rejected [type: event, label: "Rejected", icon: x-circle]
}

System [color: orange] {
  OCR extract date & amount [icon: calendar]
  Check amount [type: gateway, icon: filter]
  "Auto-approve?" [type: gateway, icon: check]
  "Auto-approved" [type: event, icon: thumbs-up]
  Send to manager [icon: send]
  Process reimbursement [icon: credit-card]
}

Manager [color: green] {
  Review expense [icon: eye]
  Approve? [type: gateway, icon: check]
  Approved [type: event, icon: thumbs-up]
  Rejected [type: event, icon: x-circle]
}

// Connections within User pool
Login > Access confirmed
Access confirmed > Start new expense report
Start new expense report > Upload receipts

// User to System (dashed message flow)
Upload receipts -- OCR extract date & amount : Receipts

// System pool
OCR extract date & amount > Check amount
Check amount > "Auto-approve?" : Amount < $500
Check amount --> Rejected : Amount > $500

// Auto-approve gateway
"Auto-approve?" > "Auto-approved" : Amount < $50
"Auto-approve?" > Send to manager : $51–$500

// Auto-approved to reimbursement
"Auto-approved" > Process reimbursement

// Send to manager to Manager pool (dashed message flow)
Send to manager -- Review expense : Expense for approval

// Manager pool
Review expense > Approve?
Approve? > Approved : Yes
Approve? > Rejected : No

// Approved to System (dashed message flow)
Approved --> Process reimbursement : Approval

// Process reimbursement to User pool (dashed message flow)
Process reimbursement --> Reimbursed : Reimbursement
Upload receipts > Reimbursed

// Rejected to User pool (dashed message flow)
Rejected --> Reimbursed : Notify user
Upload receipts > User rejected
```

![](assets/images/05e4d54b6fef62879d1f57e1c73b8e410a78769f67cda42a912b64cda68568e5-image-3e25f49c1a.png)

## Product Returns Process

```
title Product Returns Process

Customer [color: teal] {
  Return requested [type: event, icon: mail]
  Ship or drop off item [icon: truck]
  Return complete [type: event, icon: check-circle]
  "Notified: Return not accepted" [type: event, icon: alert-triangle]
}

Company [color: blue] {
  Customer Service {
    Check return eligibility [icon: check-square]
    Eligible? [type: gateway, icon: x]
    Send return instructions [icon: send]
    "Notify: Return not accepted" [icon: x-circle]
  }
  Warehouse {
    Receive & inspect item [icon: package]
    Item OK? [type: gateway, icon: x]
    Offer partial refund or return item [icon: slash]
    Approve return & update stock [icon: database]
  }
  Finance {
    "Issue refund/store credit/replacement" [icon: credit-card]
    "Notify customer: Return complete" [icon: mail]
  }
}

// Connections

Return requested > Check return eligibility
Check return eligibility > Eligible?
Eligible? > Send return instructions : Yes
Eligible? > "Notify: Return not accepted" : No
"Notify: Return not accepted" --> "Notified: Return not accepted"
Return requested > Ship or drop off item
Send return instructions > Ship or drop off item
Ship or drop off item --> Receive & inspect item
Receive & inspect item > Item OK?
Item OK? > Approve return & update stock : Yes
Item OK? > Offer partial refund or return item : No
Offer partial refund or return item --> "Issue refund/store credit/replacement"
Approve return & update stock --> "Issue refund/store credit/replacement"
"Issue refund/store credit/replacement" > "Notify customer: Return complete"
"Notify customer: Return complete" --> Return complete
Ship or drop off item > Return complete
Ship or drop off item > "Notified: Return not accepted"
```

![](assets/images/9ce75501ccfd40ee88443791fbcb62298c684180c0e7b5c2a24bed0157dc6533-image-066872e1ee.png)

## BPMN diagram syntax

### Flow objects

Flow objects are the most basic building blocks in a BPMN diagram.

Flow object definitions consist of a name followed by a set of properties including the. `type` property which determines whether it is an `**activity**`, `**event**`, or `**gateway**`. If omitted, it defaults to `activity`.

```
Place order[type: activity]
Shipped[type: event]
Approved?[type: gateway]
```

![](assets/images/7f6280ca53166876ffd633e2eb46a005b5cf456d2666ed7afa427b1c4722ba32-image-97a0631d6a.png)

Flow object names are required to be unique.

Flow objects support `type`, `icon`, `color`, and `label` properties. More on properties below.

### Pools and Lanes

A **pool** is the top-level container which usually maps to organizations or departments. A pool can contain flow objects as well as lanes.

A **lane** is a sub container inside a pool which usually maps to roles or sub-organizations.

Pool and lane definitions consist of a name followed by `{ }`. The outermost brackets are assumed to be pools and any inner nested brackets are assumed to be lanes. For example, `Online store` is the name of the pool, which contains a `Warehouse` lane, which in turn contains the `Place order`, `Shipped`, and `Approved?` flow objects.

```
Online store {
  Warehouse {
		Place order[type: activity]
		Shipped[type: event]
		Approved?[type: gateway]
	}
}
```

![](assets/images/64787192e2bd854c76caf6e4a24ed07bd1a2abc9a80bd7b4ec4bfadaa279b3ae-image-23731bb269.png)

Pools and lanes support `icon`, `color`, and `label` properties.

### Properties

Properties are key-value pairs enclosed in `[ ]` brackets that can be appended to definitions of flow objects, pools, and lanes. Properties are optional.

Here are the properties that are allowed:

| Property    | Description               | Value                                                                                                                                                                                                                                            | Default Value                   |
| :---------- | :------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------ |
| `type`      | Flow object type          | `activity`, `event`, `gateway`                                                                                                                                                                                                                   | `activity`                      |
| `icon`      | Icon                      | Icon names (e.g. `user`). See [Icons](07-icons.md) page for full list.                                                                                                                                                                           |                                 |
| `color`     | Stroke and fill color     | Color name (e.g. `blue`) or hex code (e.g. `"#000000"`- note: must be wrapped in quotes)                                                                                                                                                         |                                 |
| `label`     | Text label                | Any string. Enclose in double quotes (e.g. `"Acme Corp"`) if containing a space. Allows multiple flow objects, pools, and lanes to have the `label`.                                                                                             | Name of flow object, pool, lane |
| `link`      | Internal or external link | A fully fledged URL. Enclose in double quotes (e.g. "[https://my-internal-docs.io/api-docs](https://my-internal-docs.io/api-docs)". Supports the full gamut of external links and Eraser-specific links: diagrams, headers, and files in Eraser. |                                 |
| `colorMode` | Fill color lightness      | `pastel`, `bold`, `outline`                                                                                                                                                                                                                      | `pastel`                        |
| `styleMode` | Embellishments            | `shadow`, `plain`, `watercolor`                                                                                                                                                                                                                  | `shadow`                        |
| `typeface`  | Text typeface             | `rough`, `clean`, `mono`                                                                                                                                                                                                                         | `rough`                         |

Here are the lists of icon names:

- [General Icons](07-icons.md#general-icons)
- [Tech Logos](07-icons.md#tech-logos)
- [AWS Icons](07-icons.md#aws-icons)
- [Google Cloud Icons](07-icons.md#google-cloud-icons)
- [Azure Icons](07-icons.md#azure-icons)

The `label` property is useful if you want multiple flow objects, pools, or lanes, to have the same label since names are required to be unique. By default, the `label` is set as the name.

```
// Names need to be distinct, but labels can overlap
Employee_A [label: employee]
Employee_B [label: employee]
```

Refer to [Styling](08-styling.md) for more details and examples on the `colorMode`, `styleMode`, and `typeface` properties.

It is possible to set multiple properties by separating them using `,` like shown below:

```
Place order [type: activity, icon: flag]
```

### Connections

Connections represent show how work progresses, messages travel, or data links between elements in the process.

Here is an example of a connection between two activities:

```
Open website > Place order
```

![](assets/images/212e70160b9ee4f98f36004d0b2a4ecaa04eb8f6a5e1b813f454c660b9ca47b3-image-23cb5e00d7.png)

Here are the types of connectors:

| Connector                                                                       | Syntax | Description          |
| :------------------------------------------------------------------------------ | :----- | :------------------- |
| ![](assets/images/images-2Fdocumentation-2Fleft-to-right-arrow-513495861d.svg)  | `>`    | Left-to-right arrow  |
| ![](assets/images/images-2Fdocumentation-2Fright-to-left-arrow-76e60545da.svg)  | `<`    | Right-to-left arrow  |
| ![](assets/images/images-2Fdocumentation-2Fbi-directional-arrow-04ce406779.svg) | `<>`   | Bi-directional arrow |
| ![](assets/images/images-2Fdocumentation-2Fline-6bed582ff5.svg)                 | `-`    | Line                 |
| ![](assets/images/images-2Fdocumentation-2Fdotted-line-bf289e4dad.svg)          | `--`   | Dotted line          |
| ![](assets/images/images-2Fdocumentation-2Fdotted-arrow-bf42cb34e8.svg)         | `-->`  | Dotted arrow         |

### Connection label

It is possible to add a label to a connection. Here is an example:

```
Open website > Place order: Browse
```

![](assets/images/8dc9b6f638b06f8e37cdefa98514456cf4bd03a3935fe6b1f1fb3c60aae454df-image-0d3362eb96.png)

### Connection properties

Here are the properties that are allowed on connections (lines):

| Property | Description | Example                                                                                           |
| :------- | :---------- | :------------------------------------------------------------------------------------------------ |
| `color`  | Line color  | `Open website > Place order: Browse [color: blue]`<br>`Open website > Place order: [color: blue]` |

### Icons

Here's a [list of all the icons you can use with diagram-as-code](07-icons.md).

### Escape string

Certain characters are not allowed in names because they are reserved. To use these characters, you can wrap the entire flow object, pool, or lane name in quotes `" "`.

```
Customer {
	Open website [type: activity]
  "Place / cancel order" [type: activity]
}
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
