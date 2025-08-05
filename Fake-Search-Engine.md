## &#128204; A simple and fast text matching engine
Simple code, easy to use  
Support non-space breaking language such as Chinese, Japanese, Korean, Thai

```Java
CWNLPEngine engine = new CWNLPEngine<>(null);
engine.load(new NLPString("color the wind"));
engine.load(new NLPString("Gone with the wind"));
engine.build();

engine.doMatching("color", new CWCallback<NLPMatchResult<T>>() {
    @Override
    public NLPMatchResult<T> onSuccess(NLPMatchResult<T> result) {
        boolean result = result.isMatching()
        // Do something here
        return super.onSuccess(result);
    }

    @Override
    public void onEnd() {
        // Do something all matching completed
        super.onEnd();
    }
});

```

### $\color{red}{\textsf{Best practice:  }}$   
`engine.freeMemory`: if you does not use engine anymore 



## &#128204; Configuration

```Java
// Configure the engine
CWNLPEngine.Options opt = new CWNLPEngine.Options();
opt.caseSensitive = true;

CWNLPEngine engine = new CWNLPEngine<>(null, opt);
```

### &#128296; `opt.strip (default = true)`
Strip while space at the beginning and the end of text.  
Auto Replace multiple while spaces by a single while space for quick matching.  
For example: 
`  Color    the wind  ` -> `Color the wind`

### &#128296; `opt.caseSensitive (default = false)`
Match case-sensitive or not (uppercase and lowercase)
```Java
engine.load(new NLPString("COLOR the wind"));
engine.doMatching("color", ...)

Result:
If opt.caseSensitive = true -> no matching
If opt.caseSensitive = false -> matching
```

### &#128296; `opt.escapeSpecialChars (default = false)`
### `opt.specialChars (default = CWUnicode.LATIN_SYMBOLS)`

Allow special characters when performing the matching
```Java
engine.load(new NLPString("color %$%^$^ the wind"));

// Auto remove special characters %$%^$^
opt.escapeSpecialChars = false
engine.doMatching("color the wind", ...) -> matching

// Escape and keep comparing special characters
opt.escapeSpecialChars = true
engine.doMatching("color the wind", ...) -> not matching
```
Support more unicode character by regions
* `CHINA_CHARS`: Chinese
* `JAV_CHARS`: Japanese
* `KOR_CHARS`: Korean
* `THAI_CHARS`: Thai

### &#128296; `opt.fullMatch (default = true)`
true: full matching  
false: partial matching  
```Java
text-1: engine.load(new NLPString("color the wind"));
text-2: engine.load(new NLPString("gone with the wind"));

// Match with text-1 only
engine.doMatching("color the wind", ...)
opt.fullMatch = true

// Match with both text-1 and text-2 because
// + Text-1 contains "wind"
// + Text-2 contains "gone"
opt.fullMatch = false;
engine.doMatching("color gone", new CWCallback<NLPMatchResult<T>>() {
    @Override
    public NLPMatchResult<T> onSuccess(NLPMatchResult<T> result) {
        // trigger two times for two results
        result.isMatching() // true
    }
});
```
You can get the key matching by `result.keys`

### &#128296; `opt.greedy (default = false)`
Match to engine of text
``` Java
engine.load(new NLPString("Gone with the wind. Color the wind"));
engine.doMatching("wind", ...)

// Match with first "wind" word.
opt.greedy = false;
engine.doMatching("color", new CWCallback<NLPMatchResult<T>>() {
    @Override
    public NLPMatchResult<T> onSuccess(NLPMatchResult<T> result) {
        result.isMatching() // true

        // Match the first "wind" word
        results.indexes.get(0) // return 15: start index of first wind
        results.indexes.get(1) // return 18: end index of first wind
        return super.onSuccess(result);
    }
});

// Match with both "wind" word.
opt.greedy = true;
engine.doMatching("color", new CWCallback<NLPMatchResult<T>>() {
    @Override
    public NLPMatchResult<T> onSuccess(NLPMatchResult<T> result) {
        result.isMatching() // true

        // Match both "wind" word
        results.indexes.get(0) // return 15: start index of first wind
        results.indexes.get(1) // return 19: end index of first wind
        results.indexes.get(2) // return 30: start index of second wind
        results.indexes.get(3) // return 35: end index of second wind
        return super.onSuccess(result);
    }
});
```

### &#128296; `opt.cache (default = 0)`
Cache the result for speeding up performance
0 -> no caching   
n -> the number of caching result

```Java
text-1: engine.load(new NLPString("color the wind"));
text-2: engine.load(new NLPString("I'm fire OK"));
text-3: engine.load(new NLPString("the wind rise"));
text-4: engine.load(new NLPString("Stuck with the known, unable to see the unknown"));
opt.cache = 2

// Find in all text
// Create one cache
engine.doMatching("wind", ...); // match text-1, text-3

// Find in text-1 and text-3 only -> fast matching
// Create the second cache
engine.doMatching("wind rise", ...); // match text-3

// Get result directly from cache -> very fast matching
engine.doMatching("wind", ...); // match text-1, text-3

```

***


## &#128204; Implement INLPText

To engine can consume your data, the data model need to implement INLPText.  
For example
```Java
class YourData implements INLPText {
    @Override
    public String nlpTextId(@Nullable Context context) {
        return "id of data";
    }

    @Override
    public String nlpRawText(@Nullable Context context) {
        return "data text for searching";
    }
}
```
Note: you also can `NLPString` class if your data is simple text type only

## &#128204; Build and Rebuild
```Java
// Normal load data and build
engine.load(new NLPString("color the wind"));
engine.load(new NLPString("Gone with the wind"));
engine.build();  //  build all loaded data

// Update and rebuild  all loaded data
engine.load(new NLPString("add more text"));
engine.remove(text);
dataModel.update(text);
engine.rebuild();

// Rebuild the specific data only
data = new NLPString("new text");
engine.rebuild(data);
```

## &#128204; Other function
* `void freeMemory()`
* `void clearCache()`
* `Map<String, List<NLPMatchResult<T>>> getCaches()`
* `String getCookedText(T target)`: return data text which already parsed for processing. For example, remove whitespace
* `List<T> targets()`: return all loaded data
* `void remove(T target)`: remove given data
* `void remove(String targetId)`: remove given data by ID