### Description
This class is a growing collection of useful extensions for ScriptableObjects.

### Usage
The class contains extension methods for the ScriptableObject class itself. Call its methods as if it they were part of the ScriptableObject class.

#### Clone
Clone immediately returns a duplicate of the ScriptableObject's instance. Shorthand for `Object.Instantiate(original)`.
```cs
ScriptableObject newObject = ScriptableObject.CreateInstance("Class");
ScriptableObject objectClone = newObject.Clone();
```