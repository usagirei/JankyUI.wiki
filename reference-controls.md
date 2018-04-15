# Controls

A Control is a UI Element used to either handle how other controls are displayed, or display something

JankyUI has the following controls available:

### Common Attributes

*All* controls have a `name` and a `data-context` attribute, wether specified or not.<br />
These are *NOT* [bindable](reference-databinding), nor allowed as [resources](reference-resources)

The `name` attribute is only useful for [callbacks](reference-callbacks).<br />
The `data-context` attribute will switch the current [data context](reference-databinding) for the current [control/container](reference-controls) and all its children.

### Containers:

Containers are controls that can have more child controls inside them, to determine how they are laid-out:

* [Window](reference-controls-window)
* [Area](reference-controls-area)
* [Group](reference-controls-group)
* [ScrollView](reference-controls-scrollview)
* [Repeater](reference-controls-repeater)

### Controls:

UI Elements that display data or provide user interaction:

* [Box](reference-controls-box)
* [Button](reference-controls-button)
* [Checkbox](reference-controls-checkbox)
* [Label](reference-controls-label)
* [Scrollbar](reference-controls-scrollbar)
* [Select](reference-controls-select)
* [Slider](reference-controls-slider)
* [Space](reference-controls-space)
* [Textbox](reference-controls-space)
