# Textbox

A User Interactable Textbox.
Defaults to Simple *type*

#### Attributes:

|Name       |Type              |Description
|-          |-                 |-
|text       |String            |Current Value
|type       |Option            |Textbox Type<br /> Possible Values: `simple, multiline, password`
|mask       |Char              |Character mask for `password` type Textboxes.
|max-lenght |Integer           |Maximum allowed number of characters
|on-change  |Callback\<String\>|Called when the Textbox text changes

#### Layout Attributes:

|Name       |Type    |Description
|-          |-       |-
|width      |Float   |Width
|height     |Float   |Height
|min-width  |Float   |*Minimum* width
|min-height |Float   |*Minimum* height
|max-width  |Float   |*maximum* width
|max-height |Float   |*Maximum* height
|stretch    |Option  |Stretch Mode (use along min/max attributes)<br />Possible Values: `none, vertical, horizontal, both`