# Group

A Flexible-Size [Container](reference-controls#containers).

Child Controls are Laid-out in either a Top-to-Bottom, or Left-to-Right fashion, depending on *type*

You may also use the `<HorizontalGroup>` and `<VerticalGroup>` tags instead of `<Group type='...'>`

#### Attributes:

|Name       |Type   |Description
|-          |-      |-
|type       |Option |Layout type<br /> Possible Values: **`horizontal`** `vertical`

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

