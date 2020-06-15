# Form Fields

**Example:**

```xml
<field ... />
```

**Additional Properties:**

| Property      | Type      | Default   | Description                                                  |
| ------------- | --------- | --------- | ------------------------------------------------------------ |
| `type`        | `string`  | `NULL`    | *Required.* Type of field. Check list below                  |
| `name`        | `string`  | `NULL`    | *Required.* Name of field. Field name must be unique the form |
| `label`       | `string`  | `NULL`    | *Optional.* Label of field                                   |
| `description` | `string`  | `NULL`    | *Optional.* Description of field                             |
| `default`     | `string`  | `NULL`    | *Optional.* Default value of field                           |
| `group`       | `string`  | `general` | *Optional.* Group name where to display field                |
| `showon`      | `string`  | `NULL`    | *Optional.* Allows to conditional display of the field based on the value(s) of other field(s). |
| `showInfo`    | `boolean` | `false`   | *Optional.* Description will be display by default           |

Check the list of all field types.



## Text

**Data Type: `string|html`**

**Description:** Text Input

**Example:**

```xml
<field type="text" ... />
```

**Additional Properties:**

| Property       | Type      | Default | Description                                                  |
| -------------- | --------- | ------- | ------------------------------------------------------------ |
| `placeholder`  | `string`  | `NULL`  | Field's placeholder                                          |
| `alphanumeric` | `boolean` | `false` | If true, Then field only accept alpha numeric values         |
| `slug`         | `boolean` | `false` | If ture, Then field will display additional slug value of inserted value |
| `taggable`     | `boolean` | `false` | To enable smart tags                                         |



## Number

**Data Type: `number`**

**Description:** Number Input

**Example:**

```xml
<field type="number" ... />
```

**Additional Properties:**

| Property      | Type      | Default | Description          |
| ------------- | --------- | ------- | -------------------- |
| `placeholder` | `string`  | `NULL`  | Field's placeholder  |
| `min`         | `number`  | `NULL`  | Minimum value        |
| `max`         | `number`  | `NULL`  | Maximum Value        |
| `step`        | `number`  | `NULL`  | Step value           |
| `taggable`    | `boolean` | `false` | To enable smart tags |



## Switch

**Data Type: `boolean`**

**Description:** Switch/Toggle

**Example:**

```xml
<field type="switch" ... />
```

**Additional Properties:**

| Property | Type     | Default | Description                                                  |
| -------- | -------- | ------- | ------------------------------------------------------------ |
| `on`     | `string` | `NULL`  | Enabled Color<br />Possible Values: `primary`, `secondary`, `success`, `info`, `warning`, `danger`, `light`, `dark`, `blue`, `indigo`, `purple`, `pink`, `red`, `orange`, `yellow`, `green`, `teal`, `cyan`, `white`, `gray` |
| `off`    | `string` | `NULL`  | Disabled Color<br />Possible Values: `primary`, `secondary`, `success`, `info`, `warning`, `danger`, `light`, `dark`, `blue`, `indigo`, `purple`, `pink`, `red`, `orange`, `yellow`, `green`, `teal`, `cyan`, `white`, `gray` |



## Date

**Data Type: `string`**

**Format: `Y-m-d`**

**Description:** Date type Input

**Example:**

```xml
<field type="date" ... />
```

**Additional Properties:**

| Property      | Type     | Default | Description            |
| ------------- | -------- | ------- | ---------------------- |
| `placeholder` | `string` | `NULL`  | Placeholder            |
| `min`         | `string` | `NULL`  | Minimum date selection |
| `max`         | `string` | `NULL`  | Maximum date selection |



## Time

**Data Type: `object`**

**Format: `{hours: null, minutes: null}`**

**Description:** Time Input

**Data Struct:**

```javascript
{
  hours: null, // number, 0-23
  minutes: null // number, 0-59
}
```

**Example:**

```xml
<field type="time" ... />
```



## Textarea

**Data Type: `string|html`**

**Description:** Textarea Input

**Example:**

```xml
<field type="textarea" ... />
```

**Additional Properties:**

| Property      | Type      | Default | Description          |
| ------------- | --------- | ------- | -------------------- |
| `placeholder` | `string`  | `NULL`  | Placeholder          |
| `rows`        | `number`  | `NULL`  | Number of rows       |
| `taggable`    | `boolean` | `false` | To enable smart tags |



## Code Editor

**Data Type: `string|html|css|scss|javascript|xml|json`**

**Description:** Code Editor

**Example:**

```xml
<field type="code-editor" ... />
```

**Additional Properties:**

| Property   | Type      | Default | Description                                                  |
| ---------- | --------- | ------- | ------------------------------------------------------------ |
| `language` | `string`  | `html`  | Coding Lanaguage<br />`html|xml`, `css|scss`, `javascript|js|json` |
| `taggable` | `boolean` | `false` | To enable smart tags                                         |



## Rich Text Editor

**Data Type: `string|html`**

**Description:** Rich Text Editor

**Example:**

```xml
<field type="editor" ... />
```

**Additional Properties:**

| Property   | Type      | Default | Description          |
| ---------- | --------- | ------- | -------------------- |
| `taggable` | `boolean` | `false` | To enable smart tags |



## Color

**Data Type: `string`**

**Description:** Color Input

**Example:**

```xml
<field type="color" ... />
```

**Additional Properties:**

| Property | Type      | Default | Description            |
| -------- | --------- | ------- | ---------------------- |
| `small`  | `boolean` | `false` | Small color picker     |
| `alpha`  | `bollean` | `true`  | Enables opacity picker |
| `rgba`   | `bollean` | `true`  | RGBA converter         |



## List

**Data Type: `string|array`**

**Description:** List/Dropdown Input

**Example:**

```xml
<field type="list" ...>
  
  <optgroup label="">
    <option value=""></option>
  	...
  </optgroup>
  ...
  
  <option value=""></option>
  ...
  
</field>
```

**Additional Properties:**

| Property   | Type      | Default | Description        |
| ---------- | --------- | ------- | ------------------ |
| `multiple` | `boolean` | `false` | Multiple Selection |
| `search`   | `boolean` | `false` | Searchable         |



## Hover Animations

**Data Type: `string|classname`**

**Description:** List of Hover animations from [Hover.css](https://ianlunn.github.io/Hover/)

**Example:**

```xml
<field type="hover-animations" ... />
```



## Icon Animations

**Data Type: `string|classname`**

**Description:** List of Icon animations from [Hover.css](https://ianlunn.github.io/Hover/)

**Example:**

```xml
<field type="icon-animations" ... />
```



## Joomla Category

##### Data Type: `number|id`

**Description:** List of all Joomla categories for desired extension

**Example:**

```xml
<field type="jcategory" ... />
```

#####Additional Properties:

| Property    | Type     | Default       | Description                                                  |
| ----------- | -------- | ------------- | ------------------------------------------------------------ |
| `extension` | `string` | `com_content` | Name of the extension for which the categories will be retrieved |



## Joomla Article

##### Data Type: `number|id`

**Description:** List of all Joomla articles

**Example:**

```xml
<field type="article" ... />
```



## Joomla Modules

##### Data Type: `number|id`

**Description:** List of all Joomla modules

**Example:**

```xml
<field type="jmodule" ... />
```



## Joomla Module Position

##### Data Type: `number|id`

**Description:** List of all Joomla module positions

**Example:**

```xml
<field type="jposition" ... />
```



## Joomla Access Level

##### Data Type: `string`

**Description:** List of all Joomla access levels

**Example:**

```xml
<field type="accesslevel" ... />
```



## Joomla Language

##### Data Type: `string`

**Description:** List of available Joomla languages

**Example:**

```xml
<field type="language" ... />
```



## Joomla Menu Item

##### Data Type: `string`

**Description:** List of available Joomla menuitems

**Example:**

```xml
<field type="menuitems" ... />
```



## Joomla Chrome Style

##### Data Type: `string`

**Description:** List of available Joomla module chrome styles

**Example:**

```xml
<field type="chromestyle" ... />
```



## Google Search

##### Data Type: `no return`

**Description:** To display a google search box

**Example:**

```xml
<field type="google-autocomplete" ... />
```

#####How to use:

Google Search Input never return a value, To grab `address`, `latitude`, `longitude` of selected place you need to add `title`, `lat`, `lng` named fields, values will autofill in their respective fields on selection.



## Spacing

**Data Type: `object`**

**Format: `{top: null, right: null, bottom: null, left: null, unit: null}`**

**Description:** Spacing Input for Margin, Padding, Border Radius, Border Width, etc.

**Data Struct:**

```javascript
{
  top: null, // number
  right: null, // number
  bottom: null, // number
  left: null, // number
  unit: '', // string
}
```

**Example:**

```xml
<field type="spacing" ... />
```

**Additional Properties:**

| Property  | Type      | Default | Description                                          |
| --------- | --------- | ------- | ---------------------------------------------------- |
| `corners` | `boolean` | `false` | If true, field will represent as border radius field |

**Render Value:**

- In PHP

  ```php
  JDPageBuilder\Helper::spacingValue($value, "margin|padding|radius|border");
  ```

- In Javascript

  ```javascript
  JDBRenderer.Helper.spacingValue(value, "margin|padding|radius|border");
  ```

- Return

  ```css
  // Below example is for margin
  
  // if all values are not null and same
  margin: value;
  
  // if all values are not null and not same
  margin: top right bottom left;
  
  // if values are not null and not same
  margin-top: top;
  margin-right: right;
  margin-bottom: bottom;
  margin-left: left;
  
  // Return can be padding, border-radius, border-POSITION-radius, border-width, border-POSITION-width
  ```



## Font Family

**Data Type: `string`**

**Description:** List of font families

**Example:**

```xml
<field type="font-family" ... />
```

**Render Value:**

- In PHP

  ```php
  JDPageBuilder\Helper::fontFamilyValue($value);
  ```

- In Javascript

  ```javascript
  JDBRenderer.Helper.fontFamilyValue(value);
  ```




## Box Shadow

**Data Type: `string`**

**Description:** Box Shadow Picker

**Example:**

```xml
<field type="boxshadow" ... />
```



## Text Shadow

**Data Type: `string`**

**Description:** Text Shadow Picker

**Example:**

```xml
<field type="textshadow" ... />
```



## Gradient

**Data Type: `string`**

**Description:** Gradient Picker

**Example:**

```xml
<field type="gradient" ... />
```



## Typography

**Data Type: `object`**

**Format: `{top: null, right: null, bottom: null, left: null, unit: null}`**

**Description:** Spacing Input for Margin, Padding, Border Radius, Border Width, etc.

**Data Struct:**

```javascript
{
  family: '', // string
  size: null, // number
  sizeUnit: 'px', // string | px, em, rem, %
  alignment: '', // string | default, left, right, center, justify, inherit
  weight: '', // string | default, 100-900, normal, bold, bolder, inherit
  transform: '', // string | default, none, capitalize, uppercase, lowercase, inherit
  style: '', // string | default, normal, italic, oblique, inherit
  decoration: '', // string | default, none, underline, overline, line-through, inherit
  lineHeight: null, // number
  lineHeightUnit: 'px', // string | px, em, rem, %
  letterSpacing: null, // number
  letterSpacingUnit: 'px' // string | px, em, rem, %
}
```

**Example:**

```xml
<field type="typography" ... />
```

**Render Value:**

- In PHP

  ```php
  JDPageBuilder\Helper::typographyValue($value);
  ```

- In Javascript

  ```javascript
  JDBRenderer.Helper.typographyValue(value);
  ```

- Return

  ```css
  // Expected return if all value is applicable
  
  font-family: family;
  font-size: size;
  text-align: align;
  font-weight: weight;
  text-transform: transform;
  font-style: style;
  text-decoration: decoration;
  line-height: line-height;
  letter-spacing: letter-spacing;
  ```



## Repeatable

**Data Type: `array`**

**Description:** Repeats a form

**Example:**

```xml
<field type="repeatable" ...>
  <form>
    <field ... />
    ...
  </form>
</field>
```

**Additional Properties:**

| Property           | Type      | Default               | Description                                                  |
| ------------------ | --------- | --------------------- | ------------------------------------------------------------ |
| `item-title`       | `string`  | `Item #index`         | Item Title                                                   |
| `item-icon`        | `string`  | `NULL`                | Item Icon                                                    |
| `item-title-field` | `string`  | `Value of item-title` | Item Title, `name` of Title Field                            |
| `item-icon-field`  | `string`  | `Value of item-icon`  | Item Icon, `name` of Icon Field                              |
| `taggable`         | `boolean` | `false`               | To export tags for smart tags<br />`tag-key` attribute is required to export tags for smart tags |
| `tag-key`          | `string`  | `NULL`                | `name` of Tag Field                                          |
| `tag-exclude`      | `json`    | `NULL`                | `json` contition to exclude fields from tags list            |



## Slider

**Data Type: `object`**

**Format: `{value: null, unit: null}`**

**Description:** Slider Input with/without unit

**Data Struct:**

```javascript
{
  value: null, // number
  unit: '', // string
}
```

**Example:**

```xml
<field type="slider" ... />
```

**Additional Properties:**

| Property | Type     | Default | Description                                                  |
| -------- | -------- | ------- | ------------------------------------------------------------ |
| `min`    | `number` | `null`  | Minimum value                                                |
| `max`    | `number` | `null`  | Maximum value                                                |
| `step`   | `number` | `null`  | Step Value                                                   |
| `unit`   | `string` | `null`  | Selected Unit                                                |
| `units`  | `string` | `null`  | Units for selection<br />Comma Separated<br />For Example: `px,em,rem,%,vh,vw,pt` |

**Validating Value:**

To check value is usable or not.

- In PHP

  ```php
  \JDPageBuilder\Helper::checkSliderValue($value);
  ```

- In Javascript

  ```javascript
  JDBRenderer.Helper.checkSliderValue(value);
  ```



## Image

**Data Type: `string`**

**Description:** Image Input, Opens a media manager, provides options to select image from different sources (Upload, Url, Pixabay, etc.) 

**Example:**

```xml
<field type="image" ... />
```

**Render Value:**

- In PHP

  ```php
  \JDPageBuilder\Helper::mediaValue($value);
  ```

- In Javascript

  ```javascript
  JDBRenderer.Helper.mediaValue(value);
  ```



## Video

**Data Type: `string`**

**Description:** Video Input, Opens a media manager, provides options to select video from different sources (Upload, Url, Pixabay, etc.) 

**Example:**

```xml
<field type="video" ... />
```

**Render Value:**

- In PHP

  ```php
  \JDPageBuilder\Helper::mediaValue($value);
  ```

- In Javascript

  ```javascript
  JDBRenderer.Helper.mediaValue(value);
  ```



## Radio

**Data Type: `string`**

**Description:** Radio Input

**Examples:**

- Default Style

  ```xml
  <field type="radio"  ...>
    <option value=""></option>
    ...
  </field>
  ```

- Image Style

  ```xml
  <field type="radio" radiotype="image" ...>
    <option value="" image=""></option>
    ...
  </field>
  ```
  
- SVG Style

  ```xml
  <field type="radio" radiotype="svg" ...>
    <option value="" svg=""></option>
    ...
  </field>
  ```
  
- Buttons Style

  ```xml
  <field type="radio" radiotype="button" ...>
    <option value=""></option>
    <option value="" icon=""></option>
    ...
  </field>
  ```

**Additional Properties:**

| Property    | Type      | Default   | Description                                                  |
| ----------- | --------- | --------- | ------------------------------------------------------------ |
| `radiotype` | `string`  | `default` | Type of representation<br />`default`, `image`,  `svg`, `icon`, `buttons` |
| `icononly`  | `boolean` | `false`   | Display only Icons                                           |



## Checkbox

**Data Type: `array`**

**Description:** Checkbox Input

**Example:**

```xml
<field type="checkbox"  ...>
  <option value=""></option>
  ...
</field>
```



## Icon

**Data Type: `string|classname`**

**Description:** Icon Selector

**Example:**

```xml
<field type="icon"  ... />
```



## Type Tags

**Data Type: `string|tagname`**

**Description:** Provides list of typography tags

**Possible Values:** `h1`, `h2`, `h3`, `h4`, `h5`, `h6`, `p`, `span`, `small`

**Example:**

```xml
<field type="typetag"  ... />
```



## Header

**Data Type: `no return	`**

**Description:** Provides a form heading

**Example:**

```xml
<field type="header_tag" value="h1|h2|h3|h4|h5|h6|p|small|mark|abbr|blockquote|code|pre" label="..label" />
```



## Spacer

**Data Type: `no return	`**

**Description:** Provides a form spacer or sub-heading

**Example:**

```xml
<field type="spacer" label="null|..label" />
```



## Alert

**Data Type: `no return	`**

**Description:** Provides an alert

**Example:**

```xml
<field type="alert" label="primary|secondary|info|warning|error|success" description="..description" />
```