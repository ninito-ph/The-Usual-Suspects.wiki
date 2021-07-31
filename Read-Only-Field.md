### Description
The show if attribute easily provides the functionality of making fields only readable through the inspector. Take a look at the example below.

### Usage
```cs
[SerializeField, ReadOnlyField]
private int number = 10;
```

This will make it so that the `number` field is greyed-out and only readable in the inspector.

### Showcase
![Showcase Image](https://i.imgur.com/hEHi9N7.png)