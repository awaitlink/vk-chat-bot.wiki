> The full keyboard example is located on the [Context](https://github.com/u32i64/vk-chat-bot/wiki/Context#keyboard) wiki page
>
> Get the [`Keyboard`](#keyboard-class) and [`Button`](#button-class) classes and `colors` object from the `Context` object (assuming your `Context` object is `$`):
> ```js
> var Keyboard = $.kbd.Keyboard
> var Button = $.kbd.Button
> var colors = $.kbd.colors
> ```

### `Keyboard` class
##### Methods
- [`constructor()`](#constructor)

#### `constructor()`
> Creates a keyboard

###### Syntax
```js
new Keyboard(items, oneTime)
```

###### Parameters
Name | Required | Description
---|---|---
`items` | **No** | Array of arrays (rows) of buttons
`oneTime` | **No** | Boolean, `false` is default; `true` **=>** disappear after button press

###### Example
```js
var kbd = new Keyboard([
  // One row
  [
    new Button('Maximum rows is 10, columns - 4.')
  ],
])
```

### `Button` class
##### Methods
- [`constructor()`](#constructor)

#### `constructor()`
> Creates a button

###### Syntax
```js
new Button(label, color, payload)
```

###### Parameters
Name | Required | Description
---|---|---
`label` | **No** | Button label
`color` | **No** | See color options below
`payload` | **No** | See [VK Bots docs](https://vk.com/dev/bots_docs_3) **->** Section **4.3** for details

###### Example
```js
new Button('Default')
new Button('Default', colors.default)
new Button('Default', colors.default, {a: "b"})

new Button('Primary', colors.primary)
new Button('Negative', colors.negative)
new Button('Positive', colors.positive)
```
