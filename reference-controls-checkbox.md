# Checkbox

Similar to the [Label](reference-controls-label), but has a interactable part that can be checked by the user.

#### Attributes 

|Name       |Type                |Description
|-          |-                   |-
|text       |String              |Text to be displayed, can be null
|image      |Image               |Image to be displayed, can be null
|checked    |Boolean             |Checkbox State
|on-change  |Callback\<Boolean\> |Called when the Checkbox state changes.<br />Argument determines checked state.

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
