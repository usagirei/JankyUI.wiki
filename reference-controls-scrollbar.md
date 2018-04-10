# Scrollbar

A Standalone Scrollbar

#### Attributes:

|Name       |Type              |Description
|-          |-                 |-
|type       |Option            |Orientation.<br />Possible Values: **`horizontal`** `vertical`
|size       |Float             |Thickness
|value      |Float             |Current Value
|min-value  |Float             |Value at the Start (Left, Top) Position
|max-value  |Float             |Value at the End (Right, Bottom) Position
|on-change  |Callback\<Float\> |Called when the Scrollbar value changes.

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
