This takes in a HTML-String with variables and produces a new HTML-String with the correct values for the variables.

- [Features](#features)
- [Functions](#functions)
- [Data Format](#data%20format)
- [Settings](#settings)
- [Formatters](#formatters)
- [Source-Code](https://github.com/Sm3xx/JS-Snippets/blob/master/HTML-Renderer.js)

<br>

## Features

- Value Coloring (different colors for negative, neutral and positive numbers)
- Replacing Booleans
- Replacing empty values

<br>

## Functions


### `WRITER.renderHTML(obj)`
Replaces all given variables in a html-string with the given data and puts the string into the HTML-Element defined by the **targetid**.

```js
WRITER.renderHTML({
    targetid: 'timesTable',
    html: htmlTemplate,
    data: dataSet,
    tableHdr: table,
    settings: {
        formatter: {}
    }
});
```

- **targetid**: The ID of the HTML-Element where the HTML should be rendered into
- **html**: HTML-Template with variables in it
- **data**: Single JSON-Object or an Array with JSON-Objects in it with equal propertynames like the variable names in the HTML-Template
- **tableHdr**: Table Header if the rendered HTML is content of a table - Optional
- **settings**: some settings for the earlier mentioned features - Optional
- **formatter**: Custom functions to format values specificly - Optional

<br>

### `WRITER.getHtmlString(template, data, beginning, ending)`
Returns a HTML String with the replaced variables of the string.

```js
WRITER.getHtmlString(html, data);
```

- **html**: HTML-Template with variables in it
- **data**: Single JSON-Object or an Array with JSON-Objects in it with equal propertynames like the variable names in the HTML-Template

<br>

## Data Format
As mentioned earlier the format for the data that is given to those functions has to be a JSON-Object or an Array of JSON-Objects.

```js
var htmlTemplate = "<p>{{name}}</p>";

var dataObject = {name: "Max Mustermann"};

var dataArray = [
  {name: "Max Mustermann"},
  {name: "Maxime Musterfrau"}
]
```

<br>

## Settings

### `noEmpty`
This setting will replace every emtpy string with the given string of the setting

```js
settings: {
  noEmpty: "-"
}
```

### `valueColoring`
This setting will change the color of the value in the HTML string to the defined colors.

```js
settings: {
  valueColoring: {
    colors: ["negativ-Color", "neutral-Color", "positive-Color"],
    elements: []
  }
}
```

- **colors**: Enter the color code for the values - neutral color is optional
- **elements**: Enter the id of every element that should have value coloring

### `replaceBool`
Replaces the values **true** or **false** with the given characters.

```js
settings: {
  replaceBool: ["true", "false"]
}
```

The first element of the array is the character for the **true** value and the second for the **false** value.

<br>

## Formatters
To format a specific value in a special way, you can add a formatter function. The JSON-Property name needs to be the same as the variable name in the HTML String. Furthermore the function needs to accept a variable and at the end it has to return the final value that should be put into the HTML String.

```js
settings: {
  formatter: {
    name: (value) => value.toLowerCase();
  }
}
```