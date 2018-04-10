# Select

A Control that can display a group of Option Buttons

Unlike the [Button](reference-controls-button), the buttons can't be clicked repeteadly, 
instead they keep their state until another one is pressed.

#### Attributes:

|Name          |Type               |Description
|-             |-                  |-
|texts         |Array\<String\>    |Texts to be displayed, can be null
|images        |Array\<Image\>     |Images to be displayed, can be null
|columns       |Integer            |Nuber of **Columns** to layout the buttons in, 0 to layout in a single **Row**
|selected-index|Integer            |Zero-Based Index of the current selected button
|on-change     |Callback\<Integer\>|Called when the selected index changes.<br />Argument determines selected index.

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
