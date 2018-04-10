# Button

An Interactable Button.
Can display Text, Image, or Both

A Button of `repeat` type will keep calling its callback while its held down.

A Button of `normal` type will only call its call its callback once its no longer held down after being pressed (One Click Cycle).

#### Attributes:

|Name       |Type    |Description
|-          |-       |-
|type       |Option  |Button Type.<br />Possible Values: **`normal`** `repeat`
|text       |String  |Text to be displayed, can be null
|image      |Image   |Image to be displayed, can be null
|on-click   |Callback|Called when the button is clicked/held

#### Layout Attributes:

|Name       |Type    |Description
|-          |-       |-
|width      |Float   |Width
|height     |Float   |Height
|min-width  |Float   |*Minimum* width
|min-height |Float   |*Minimum* height
|max-width  |Float   |*Maximum* width
|max-height |Float   |*Maximum* height
|stretch    |Option  |Stretch Mode (use along min/max attributes)<br />Possible Values: `none` `horizontal` `vertical` `both`

### Common Attributes (Not Bindable):

|Name        |Type      |Description
|-           |-         |-
|name        |Identifier|Control Name. Used for Callbacks
|data-context|Identifier|Changes Data Context Property
