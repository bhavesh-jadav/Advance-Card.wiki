## General
There are two extra settings that are present in **General** section.
* **Alignment**: Align content of card to either left, right or center.
* **Alignment Spacing**: Defines spacing from border when content is left or right align.

## Data Label
This property allow you to change how main data is being displayed on visual.
* **Color**: Select color for main data field.
* **Display Unit**: Format number in thousands, millions, billion, trillion or none (no formatting).
* **Value Decimal**: Define decimal places for decimal number.
* **Font Size**: Font size of data field value.
* **Font Family**: Select which font for value.
* **Bold**: Enabling this makes data label value bold.
* **Italic**: Enabling this makes data label value italic.

## Category Label
This property allow you to change how category or name of data label is being displayed on visual. If this property is turned off, then no category label will be visible on visual.
* **Color**: Select color for category field.
* **Font Size**: Font size of data field value.
* **Font Family**: Select which font for value.
* **Bold**: Enabling this makes category field value bold.
* **Italic**: Enabling this makes category field value italic.

## Prefix Label
By default, this property is turned off. If you turn this property on and enter some text in **Text** field, then that text will be displayed as prefix to data label.
* **Text**: Prefix text which will be visible before data label value.
* **Color**: Select color for prefix text.
* **End Spacing**: Spacing between prefix label and data label.
* **Font Size**: Font size of data field value.
* **Font Family**: Select which font for value.
* **Bold**: Enabling this makes prefix field value bold.
* **Italic**: Enabling this makes prefix field value italic.

## Postfix Label
By default, this property is turned off. If you turn this property on and enter some text in **Text** field, then that text will be displayed as postfix to data label.
* **Text**: Postfix text which will be visible after data label value.
* **Color**: Select color for post text.
* **Start Spacing**: Spacing between postfix label and data label.
* **Font Size**: Font size of data field value.
* **Font Family**: Select which font for value.
* **Bold**: Enabling this makes postfix field value bold.
* **Italic**: Enabling this makes postfix field value italic.

## Fill
Specify background or fill properties for visual. This fill property differs from default Power BI **Background** property. You can use this **Fill** property in conjunction with Power BI **Background** property.
* **Color**: Select fill color for card background.
* **Show Image**: If enabled it will show image in the background based on **Image URL** and **Image Padding**.
* **Image URL**: Will appear when **Show Image** is enabled. Specify the absolute URL of the image.
* **Image Padding**: Specify image padding from border in px.

You can specify both fill color and Background image. Image will be on top of fill color and conditional formatting will still apply to fill color.

## Show Stroke
By default this property is disabled. If enabled, it will display stroke around visual based on following settings. This is different from default **Border** property of Power BI. 
* **Color**: Select color for stroke.
* **Stroke width**: width of the stroke.
* **Corner Radius**: Radius for round corner of the stroke. Only applies when corners are round.
* **Stroke Type**: Select stroke type i.e. Solid, dashed or dotted.
* **Stroke Array(Advance)**: This field is use to achieve advance stroke style. See [this document](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/stroke-dasharray) for possible values.
* **Top Left**: Display top left corner as round corner.
* **Top Right**: Display top right corner as round corner.
* **Bottom Left**: Display bottom left corner as round corner.
* **Bottom Right**: Display bottom right corner as round corner.
* **Top Left Inward**: Flip top left round corner.
* **Top Right Inward**: Flip top right round corner.
* **Bottom Left Inward**: Flip bottom left round corner.
* **Bottom Right Inward**: Flip bottom right round corner.

## Conditions
By default this property is disabled. If enabled, this property will be used to apply conditional formatting to visual. By default it uses **Data Field** value to compare. But if there is some numeric field is added in **Condition Field**, then that field value will be use to compare with specified conditions. The conditions are evaluated from top to bottom i.e. as soon as one condition becomes true, conditions after that will not be evaluated.
* **No. of Conditions**: Specify number of conditions to be used for conditional formatting. Max 10 conditions you can specify.
* **Data Label**: If enabled, applies conditional formatting to data label.
* **Category Label**: If enabled, applies conditional formatting to category label.
* **Prefix Label**: If enabled, applies conditional formatting to prefix label.
* **Postfix Label**: If enabled applies conditional formatting to postfix label.  

**Note**: If you just want to change background color, then turn off all 4 label properties mentioned above and select color in **Then Background Color** as mentioned below. **Fill needs to enabled for background color to work in Conditions.**

Below fields will be generated based on **No. of Conditions** value. For e.g. No. of Conditions is specified as 3, then below fields will be generated 3 times.
* **If Value is**: Select conditions such as >, >=, =, <, <=.
* **Value**: Enter value which will be compared with either data field value or condition field value if present.
* **Then Foreground Color**: Change foreground color of data label, category label, prefix label and postfix label(based on selection) if condition is true.
* **Then Background Color**: Change background color if condition true.

## Tooltip
By default this property is disabled. If enabled, visaul will display tooltip based on value added in **Tooltip Field** and following fields.
* **Title**: Enter title for custom text content.
* **Content**: Enter text content.  

There will be extra properties generated based on numeric field present in Tooltip fields which allows you to format number in Thousands, Millions etc. and also allows you to specify the decimal places.

## About
This section will contain information about this visual and some useful links.
* **Version**: Version of the visual that you are using.
* **Help URL**: Link to website with documentation.
