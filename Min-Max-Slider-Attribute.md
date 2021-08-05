### Description
The Min Max Slider attribute creates a slider with two handles which can define a range. It can only be applied over Vector2 and Vector2Int. Take a look at the example below.

### Usage
```cs
[SerializeField, MinMaxSlider(0f, 100f)]
private Vector2 slider;
```

Notably, the minimum and maximum of the slider are store into the Vector2/Vector2Int's x and y fields, respectively.

### Showcase
![Showcase GIF](https://i.imgur.com/HVHl4uP.gif)