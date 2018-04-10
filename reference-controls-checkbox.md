# Checkbox

Similar to the [Label](reference-controls-label), but has a interactable component that can be checked by the user.

# Attributes 

|Name       |Type                |Description
|-          |-                   |-
|checked    |Boolean             |Checkbox State
|height     |Float               |Height
|image      |Image               |Image to be displayed, can be null
|max-height |Float               |*Maximum* height
|max-width  |Float               |*maximum* width
|min-height |Float               |*Minimum* height
|min-width  |Float               |*Minimum* width
|on-change  |Callback\<Boolean\> |Called when the Checkbox state changes.<br />Argument determines checked state.
|stretch    |Option              |Stretch Mode (use along min/max attributes)<br />Possible Values: `none, vertical, horizontal, both`
|text       |String              |Text to be displayed, can be null
|width      |Float               |Width