### Description
The template Singleton class allows you to simply inherit from it and make your class a Singleton.

### Usage
```cs
public class NewClass : Singleton<NewClass> { }
```

Inheriting from the Singleton class gives the child class a static `Instance` field, which can be used to get a reference to it. 

The Singleton class also includes certain safety features, such as a warning when something attempts to create a second instance of a Singleton or when something attempts to access an uninitialized Singleton. 

Furthemore, it also provides an option in the inspector to mark the Singleton for cross-scene permanency.