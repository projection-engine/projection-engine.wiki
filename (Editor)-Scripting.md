New Scripts can be created on the content browser under the "New Component" label (context menu).

### Overview

Scripts/Components are created using JavaScript classes. See the template below:

```javascript
 class MyComponent extends Component {
    myNumber = 10

    constructor(entity) {
        super()
    }

    onUpdate() {
        console.log(this.entity)
    }

    // Component metadata
    _icon = "category"
    _name = "My component"
    _props = [
        Component.number("My example input", "myNumber")
    ]
}

return MyComponent // Required return statement for class reference
```

### Structure

#### Extends component

```javascript
class MyComponent extends Component 
```

Every component has to extend the original `Component` class (It is required to have integration with the inspector
view).

#### Constructor

```javascript
   constructor(entity)
{
    super()
}
```

The constructor method will be called when the render loop starts, you will receive as parameter the entity reference to
which the component is linked to.
It is also necessary to call the `super` method since we are extending the Component class.

#### Properties

Properties can be declared like any other class in JavaScript.

##### Reserved properties

The Component class has some reserved keys, those are:

```javascript
_icon // Icon on the Inspector view
_name // Component name
_props // Dynamic inputs 
#entity // Entity reference linked after constructor execution (cannot be changed)
id // Component unique UUID 
```

##### Dynamic inputs

By changing the `_props` attribute you can declare dynamic inputs that will appear in the Inspector view.

Props have to be declared using the static methods present on the Component class:

```js
number(label, key, max, min, increment = .1, isAngle, realtime=true, disabledIf) 
array(labels, key, precision,  increment, max, min, isAngle, disabledIf)
string(label, key) 
options(label, key, options)
color(label, key) 
boolean(label, key)
image(label, key) 
mesh(label, key)
```
Examples:

```js
_props = [
    Component.group("Group label", [ // Group of inputs 
        Component.array(["X", "Y", "Z"], "Key") // Array of numbers input
    ]),
    Component.number("Label", "Key"),
    Component.color("Label", "Key"),
    Component.boolean("Label", "Key")   
]
```

#### Methods

##### Constructor:
Called on Render loop initialization

##### onUpdate:
Called every frame if present

#### OBS:
1. Changes made to script will only be loaded after change on execution state (Started play or finished play).
2. It is **REQUIRED** to have the `return` statement present on the script itself. 
3. You can only have one instance of a script present on an entity.

