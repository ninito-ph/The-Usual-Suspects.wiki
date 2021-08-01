### Description
The require field attribute helps highlight dependencies that must/should be filled in scripts. They world simply by making the field a different color if they are empty. Take a look at the example below.

### Usage
```cs
[SerializeField, RequireField]
private GameObject errorIfNotFilled;

[SerializeField, RequireField(RequireFieldAttribute.RequiredFieldType.Warning)]
private GameObject warningIfNotFilled;

[SerializeField, RequireField(RequireFieldAttribute.RequiredFieldType.Exception)]
private GameObject exceptionIfNotFilled;
```

To mark a field as necessary, you need simply add the RequireField attribute over it. As you can see, you also have additional options to specify the consequences of leaving the dependency unfulfilled, which causes them to be displayed in different colors.

Using the proper consequence in the attribute is entirely optional. If you find its simpler to simply use the default red 'Error' consequence, by all means, use it.

### Showcase
![Showcase GIF](https://i.imgur.com/Op957JS.gif)