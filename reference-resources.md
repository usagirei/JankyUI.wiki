# Resources

JankyUI Supports Resource "Binding".

Similar to [Data Bindings](reference-databinding), these can be used to change what is displayed without changing the XML, but unlike data bindings, these can't be changed once set.

Resources are also a standalone entity from the [ViewModel](reference-viewmodel).

They are useful for information you may need to change when instantiating a JankyUI Window, but such information is not directly related to the ViewModel, such as Button Texts, Labels, and Images.

Think of them as Template Variables

## Naming
Resource names must adhere to the following format:
* One character from A to Z or a underscore (No digits, Case insensitive)
* One character from A to Z, 0 to 9, or a underscore (Case insensitive)

#### Valid Examples:
`Identifier`, `_identifier`, `i_am_valid`, `_123`, `_abc123`

#### Invalid Examples:
`123abc`, `with spaces`, `special$character`

## Notation

Resource declaration on the XML side are put inside the `Resources` tags:
```xml
<Resources>
   <Resource key='ResourceString' value='Some Value' />
   <Resource key='ResourceImage' value='res:///MyTexture.png;MyAssembly' />
</Resources>
```

Resources "Bindings" on the XML side are identified by the # before the Member name inside the XML Node attribute:
```xml
<Label text='#ResourceString' />
<Label image='#ResourceImage' />
```

If your text has to start with the # character and it is not a Binding, escape it with another # character: 
```xml
<Label text='##I Am Not a Resource' />
```

## Image Assets

Resources support special notation for loading Textures to use with your UI

The Notation is any of the following:
* `res:///Embedded.Resource.Name.png;AssemblyName`
* `res:///Embedded/Resource/Name.png;AssemblyName`

Embedded Resource Name is the Path inside your project where the embedded resource resides, without the Default Namespace.

AssemblyName is either the short name, or the fully qualified name of the assembly to read the resource from.

## Arrays

Some controls, such as [Select](reference-controls-select), support more than one item to display.

Declaring two resources with the same key, will internally combine them into the appropriate representation for the target property:
```xml
<Resources>
   <Resource key='StringArray' value='First Value' />
   <Resource key='StringArray' value='Second Value' />
</Resources>
```

You may also manually declare the array items by separating them with a `|` character:
```xml
<Resources>
   <Resource key='StringArray' value='First Value|Second Value' />
</Resources>
```

Combining Image Resources is also valid
```xml
<Resources>
   <Resource key='ImageArray' value='res:///Embedded/Resource/A.png;AssemblyName' />
   <Resource key='ImageArray' value='res:///Embedded/Resource/B.png;AssemblyName' />
</Resources>
```
```xml
<Resources>
   <Resource key='ImageArray' value='res:///Embedded/Resource/A.png;AssemblyName|res:///Embedded/Resource/B.png;AssemblyName' />
</Resources>
```