### Description
The show if attribute easily provides the functionality of hiding fields in the inspector if a bool is false. Take a look at its usage below

### Usage
```cs
[SerializeField]
private bool showNumber = true;

[SerializeField, ShowIf(nameof(showNumber))]
private int number = 10;
```

This will make it so that the `number` field only shows in the inspector if the field `showNumber` is `true`. Notably, the condition for ShowIf must be the name of a field or an auto property with a backing field, otherwise it will not work.

### Showcase
![Showcase GIF](https://i.imgur.com/tTd3k7K.gif)