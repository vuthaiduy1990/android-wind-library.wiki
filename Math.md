# CWMathUtils

## &#128204; Round number

* `double round(double value, int places)`
* `float round(float value, int places)`

**Example:**
```Java
round(1.14, 0) = 1
round(1.14, 1) = 1.1
round(1.14, 2) = 1.14
round(1.15, 1) = 1.2
round(-1.15, 1) = -1.1
round(1.16, 1) = 1.2
round(-1.16, 1) = -1.2
```

## &#128204; Truncate number

`float truncate(float value, int places)`

**Example:**
```Java
truncate(1.14f, 0) = 1
truncate(1.14f, 1) = 1.1
truncate(1.14f, 2) = 1.14
truncate(1.15f, 1) = 1.1
round(-1.15f, 1) = -1.1
round(1.16f, 1) = 1.1
round(-1.16f, 1) = -1.1
```

## &#128204; Random number

* `int random(int min, int max)`
* `float random(float min, float max)`
* `double random(double min, double max)`

## &#128204; Shuffle array

* `int[] shuffle(int start, int end)`
* `<T> T[] shuffle(Class<T> clazz, T[] array, boolean keepOrigin)`
* `<T> T[] shuffle(Class<T> clazz, T[] array)`
* `<T> List<T> shuffle(List<T> list, boolean keepOrigin)`
* `<T> List<T> shuffle(List<T> list)`

**Example:**
```Java
// Shuffle number in range
shuffle(0, 5) -> [4, 3, 1, 0, 2]

// Shuffle an array and keep origin array
// + Origin keep unchanged
// + shuffle = ["never", "The", "story", "ending"]
String[] origin = new String[]{"The", "never", "ending", "story"};
String[] shuffle = CWMathUtils.shuffle(String.class, origin);

// Shuffle and modify origin
// origin = ["never", "The", "story", "ending"]
String[] origin = new String[]{"The", "never", "ending", "story"};
CWMathUtils.shuffle(String.class, origin, false);
```