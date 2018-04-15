# Syntax

JankyUI uses XML to represent a Window.

Each *Tag* represent a part of the User Interface, with its *Attributes* determining how or what it displays/does.

A Janky UI XML is Composed of:

* `JankyUI` tag 
  * With the `xmlns='janky://Schema/v1'` attribute/namespace for Schema Validation
  * A `Window` tag [Required]
  * A `Resources` Tag [Optional]

## Tags

Tags are separated in two categories: [**Containers** and **Controls**](reference-controls)

**Containers** can have children Tags, and are used to group controls in a particular way.

These tags are Containers: `Window`, `Area`, `Group`, `ScrollView`, `Repeater`

**Controls** on the other hand, are final nodes and can't have child nodes.

These tags are Controls: `Box`, `Button`, `Checkbox`, `Label`, `Scrollbar`, `Select`, `Slider`, `Space`, `Textbox`, 

## DataBinding

All [**containers** and **controls**](reference-controls) support [data binding](reference-databinding).

Data Binding is denoted by the `@Identifier` notation inside an *Attribute* of a *Tag*

## Callbacks 

Some [**controls**](reference-controls) support method binding for [callbacks](reference-callbacks).

Method Binding is also denoted by the `@Identifier` notation inside an *Attribute* of a *Tag*

## Resources

All [**containers** and **controls**](reference-controls) support [resources](reference-resources).

Resource "Binding" is denoted by the `#Identifier` notation inside an *Attribute* of a *Tag*

## Example UI XML

```xml
<?xml version="1.0" encoding="utf-8" ?>
<JankyUI xmlns='janky://Schema/v1'>
  <Window width='400' height='400' title='Window Title'>
    <Group type='vertical'>
      <Label text='I Am Inline' />
      <Button text='#BUTTON_TEXT' on-click='@IAmABinding' />
      <Box image='#BOX_IMAGE' />
    </Group>
  </Window>
  <Resources>
    <Resource key='BUTTON_TEXT' value='I am a Resource'/>
    <Resource key='BOX_IMAGE' value='res:///MyTexture.png;MyAssembly'/>
  </Resources>
</JankyUI>
```
