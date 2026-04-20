# Styling

Eraser's diagram-as-code offers basic styling options that can be applied at the diagram level or the node/group level.

Here's an overview of all the syntax.

| Property    | Values                          | Default value | Syntax example     |
| :---------- | :------------------------------ | :------------ | :----------------- |
| `colorMode` | `pastel`, `bold`, `outline`     | `pastel`      | `colorMode bold`   |
| `styleMode` | `shadow`, `plain`, `watercolor` | `shadow`      | `styleMode shadow` |
| `typeface`  | `rough`, `clean`, `mono`        | `rough`       | `typeface clean`   |

## `colorMode`

Color mode gives you the ability to control the lightness of the fill colors

- `pastel`: Generally lighter fill (default)
- `bold`: Generally darker fill
- `outline`: Transparent fill

Here are examples of `colorMode` being applied across diagram types.

![](assets/images/ae56b4d-image-c020c06dc5.png)

Here are syntax examples of `colorMode` being applied at the diagram level and at the node level:

```
// diagram level application
colorMode bold

// node level application
Server [color: green, colorMode: bold]

```

## `styleMode`

Style mode gives you the ability to apply embellishments.

- `shadow`: Apply a shadow behind nodes and groups (default)
- `plain`: No shadows or watercolor
- `watercolor`: Apply a watercolor look to nodes and groups

Here are examples of `styleMode` being applied.

![](assets/images/ef37099-image-e552371af4.png)

Here are syntax examples of `colorMode` being applied at the diagram level and at the node level:

```
// diagram level application
styleMode plain

// node level application
Server [color: green, styleMode: plain]

```

## `typeface`

Typeface gives you the ability to apply different typeface styles for text.

- `rough`: A handwriting font
- `clean`: A clean sans-serif font
- `mono`: A monospaced font

Here are examples of `typeface` being applied.

![](assets/images/152b6e8-image-f73aebce90.png)

Here are syntax examples of `typeface` being applied at the diagram level and at the node level:

```
// diagram level application
typeface clean

// node level application
Server [color: green, typeface: clean]

```
