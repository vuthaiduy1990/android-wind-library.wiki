### If you don't know where to store your data, just throw it to Black Hole

```Java
AnyData data = new AnyData();

// Throw your data to Black Hole
BlackHole.$.swallow(data);

// Get data from Black Hole
data = BlackHole.$.pull(AnyData.class);

// Get and remove data from Black Hole
data = BlackHole.$.poll(AnyData.class);

// Remove data from Black Hole
data = BlackHole.$.destroy(AnyData.class);
```

Technically, it's just a singleton class 😄😄😄