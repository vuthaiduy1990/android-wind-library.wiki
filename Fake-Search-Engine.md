## A simple and fast text matching engine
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
        // Do something with your matching result here
        return super.onSuccess(result);
    }

    @Override
    public void onEnd() {
        // Do something all matching completed
        super.onEnd();
    }
});


```
