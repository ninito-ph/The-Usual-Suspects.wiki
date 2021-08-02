### Description
The Serialized Dictionary is an extremely handy class that functions exactly like a normal dictionary, but is serializable by the editor. Its only drawback is that it occupies slightly more memory than a true dictionary, as it internally uses a list to serialize the dictionary's contents.

### Usage
```cs
[SerializeField]
private SerializedDictionary dictionary;
```

### Showcase
![Showcase GIF](https://i.imgur.com/zYltB2S.gif)