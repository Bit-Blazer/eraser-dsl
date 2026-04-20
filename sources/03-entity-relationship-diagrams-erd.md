# Entity Relationship Diagrams (ERD)

Visualize data models represented as **entities**, **attributes**, and **relationships**. Diagrams are created using simple [syntax](#erd-syntax).

![](assets/images/235a03b-ERD-afb3f7305d.png)

## ERD examples

Here are some examples of entity relationship diagrams (ERDs) you can create in Eraser:

## Chat App

```
users [icon: user, color: blue] {
    id string pk
    displayName string
    team_role string
    teams string
}

teams [icon: users, color: blue] {
    id string pk
    name string
}

workspaces [icon: home] {
    id string
    createdAt timestamp
    folderId string
    teamId string
}

folders [icon: folder] {
    id string
    name string
}

chat [icon: message-circle, color: green] {
    duration number
    startedAt timestamp
    endedAt timestamp
    workspaceId string
}

invite [icon: mail, color: green] {
    inviteId string
    type string
    workspaceId string
    inviterId string
}

users.teams <> teams.id
workspaces.folderId > folders.id
workspaces.teamId > teams.id
chat.workspaceId > workspaces.id
invite.workspaceId > workspaces.id
invite.inviterId > users.id
```

Open in [Eraser](https://app.tryeraser.com/workspace/kEyfkVorqhBSbL8SYFJm) to duplicate.

![](assets/images/8d12bd9-image-1b76e27120.png)

## Calendar Booking App

```
User [icon: user] {
  id Int pk
  username String
  email String
  avatar String
  createdDate DateTime
}

Booking [icon: clock] {
  id Int pk
  userId Int
  title String
  startTime DateTime
  endTime DateTime
  location String
  eventTypeId Int
  destinationCalendarId Int
}

EventType [icon: list] {
  id Int pk
  userId Int
  teamId Int
  hidden Boolean
  length Int
}

ApiKey [icon: key]{
  id String pk
  userId Int
  appId String
  hashedKey String
}

App [icon: grid] {
  slug String
  dirName String
  keys Json
  createdAt DateTime
}

Webhook [icon: link] {
  id String pk
  userId Int
  appId String
  active Boolean
}

DestinationCalendar [icon: calendar] {
  id Int pk
  userId Int
  integration String
  eventTypeId Int
}

// Booking.eventTypeId < EventType.id
Webhook.appId > App.slug
Webhook.userId > User.id
// Webhook.eventTypeId > EventType.id
App.slug > ApiKey.appId
User.id < Booking.userId
EventType.userId <> User.id
User.id > ApiKey.userId
DestinationCalendar.id > Booking.destinationCalendarId
DestinationCalendar.userId < User.id
DestinationCalendar.eventTypeId < EventType.id
```

Open in [Eraser](https://app.tryeraser.com/workspace/CYEbanrVIJCMawsBiTJx) to duplicate.

![](assets/images/0bce62d-image-6aa22cb316.png)

## Form Builder App

```
User [icon: user] {
  id Int
  firstname String
  lastname String
  email String
  emailVerified DateTime
}

Form [icon: check-square] {
  id String
  ownerId Int
  name String
  formType FormType
  createdAt DateTime
}

Pipeline [icon: filter] {
  id String
  name String
  formId String
  events PipelineEvent
  createdAt DateTime
}

SessionEvent [icon: zap]{
  id String
  submissionSessionId String
  type String
  createdAt DateTime
}

SubmissionSession [icon: clock]{
  id String
  formId String
  createdAt DateTime
}

NoCodeForm [icon: check-square] {
  id String
  published Boolean
  closed Boolean
  formId String
}

User.id < Form.ownerId
Form.id < Pipeline.formId
Form.id < SubmissionSession.formId
Form.id < NoCodeForm.formId
SubmissionSession.id < SessionEvent.submissionSessionId
```

Open in [Eraser](https://app.tryeraser.com/workspace/flfUIEzzywMpjYL7ZC0C) to duplicate.

![](assets/images/bddf0e9-image-907f98bf8c.png)

## ERD syntax

### Entities

Entities correspond to database tables or similar. Entities contain attributes.

Entity definitions consist of a name followed by `{ }`. For example, `users` is the name of the entity below and it contains attributes `id` and `displayName`.

```
users {
id string
displayName string
}
```

![](assets/images/5f7c92b-image-139440e856.png)

It is possible for entities to contain nothing like the below.

```
users { }
```

![](assets/images/2f9153e-image-afa276f934.png)

Entity names are required to be unique.

### Attributes

Attributes correspond to database table columns or similar.

Attribute definitions occur within an entity definition. They consist of a `name`, `type` (optional), and `metadata` (optional) delimited by the space character. Here is an example:

```
users {
id string pk
}
```

![](assets/images/167bdc2-image-34c74c950b.png)

Outside of a definition (e.g. in a relationship statement), attributes are referred to following the entity that they belong to, separated by a `.`. Here is an example:

```
users.teamId > teams.id
```

### Properties

Properties are key-value pairs enclosed in `[ ]` brackets that can be appended to entity definitions. Properties are optional.

It is possible to set multiple properties like shown below:

```
users [icon: user, color: blue] {
 // ...rows
}
```

![](assets/images/8e957c8-image-9941e84b7c.png)
Here are the properties that are allowed:

| Property    | Description                          | Value                                                                     | Default value |
| :---------- | :----------------------------------- | :------------------------------------------------------------------------ | :------------ |
| `icon`      | Attached icons                       | Icon names (e.g. `aws-ec2`). See [Icons](07-icons.md) page for full list. |               |
| `color`     | Stroke and fill color, when possible | Color name (e.g. `blue`) or hex code (e.g. `#000000`)                     |               |
| `colorMode` | Fill color lightness                 | `pastel`, `bold`, `outline`                                               | `pastel`      |
| `styleMode` | Embellishments                       | `shadow`, `plain`, `watercolor`                                           | `shadow`      |
| `typeface`  | Text typeface                        | `rough`, `clean`, `mono`                                                  | `rough`       |

Here are the lists of icon names:

- [General Icons](07-icons.md#general-icons)
- [Tech Logos](07-icons.md#tech-logos)
- [AWS Icons](07-icons.md#aws-icons)
- [Google Cloud Icons](07-icons.md#google-cloud-icons)
- [Azure Icons](07-icons.md#azure-icons)

Refer to [Styling](08-styling.md) for more details and examples on the `colorMode`, `styleMode`, and `typeface` properties.

### Relationships

Relationships show the attribute-level relations between entities.

Here is an example:

```
users.teamId > teams.id
```

![](assets/images/4d44cf6-image-4f55303484.png)

It is possible to omit the attribute-level details and simply show entity-level relations like this:

```
users > teams
```

![](assets/images/107892f-image-ee7826a9ee.png)

The type of connecting line represents the cardinality between the two entities. Here are the types:

| Connector                                                               | Syntax | Description  |
| :---------------------------------------------------------------------- | :----- | :----------- |
| ![](assets/images/images-2Fdocumentation-2Fone-to-many-e6beef52a1.svg)  | `<`    | One-to-many  |
| ![](assets/images/images-2Fdocumentation-2Fmany-to-one-a6b493e07e.svg)  | `>`    | Many-to-one  |
| ![](assets/images/images-2Fdocumentation-2Fone-to-one-71dc0ba3e2.svg)   | `-`    | One-to-one   |
| ![](assets/images/images-2Fdocumentation-2Fmany-to-many-c27e064792.svg) | `<>`   | Many-to-many |

If a relationship statement contains a name that has not been previously defined as an entity or attribute, an entity or attribute with that name will be created.

Here are the properties that are allowed on relationships (lines):

| Property | Description | Example                                  |
| :------- | :---------- | :--------------------------------------- |
| `color`  | Line color  | `users.teamId > teams.id [color: green]` |

### Icons

Here's a [list of all the icons you can use with diagram-as-code](07-icons.md).

### Escape string

Certain reserved characters are not allowed in entity or attribute names. However, you can still use these characters by wrapping the entire entity or attribute name in quotes `" "`.

```
"CI/CD" [icon: gear] {
    id string pk
}
```

### Styling

Styles can be applied at the diagram level. Below is an overview of the options and syntax. Refer to [Styling](08-styling.md) for more details and examples.

| Property    | Values                          | Default value | Syntax example        |
| :---------- | :------------------------------ | :------------ | :-------------------- |
| `colorMode` | `pastel`, `bold`, `outline`     | `pastel`      | `colorMode bold`      |
| `styleMode` | `shadow`, `plain`, `watercolor` | `shadow`      | `styleMode shadow`    |
| `typeface`  | `rough`, `clean`, `mono`        | `rough`       | `typeface clean`      |
| `notation`  | `chen`, `crows-feet`            | `chen`        | `notation crows-feet` |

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
