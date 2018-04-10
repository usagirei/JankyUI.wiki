# Label

A Control that can display: A Text, an Image, or Both.

Similar to the [Box](reference-controls-box), but without a border.

# Attributes 

|Name       |Type   |Description
|-          |-      |-
|text       |String |Text to be displayed, can be null
|image      |Image  |Image to be displayed, can be null
|width      |Float  |Width
|min-width  |Float  |*Minimum* width
|max-width  |Float  |*maximum* width
|height     |Float  |Height
|min-height |Float  |*Minimum* height
|max-height |Float  |*Maximum* height
|stretch    |Option |Stretch Mode (use along min/max attributes)<br />Possible Values: `none, vertical, horizontal, both`