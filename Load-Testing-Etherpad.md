Sometimes you want to know the answer to questions such as..

How many clients can use my Etherpad instance?
How many authors can use one pad?

Before you do any testing you will need to enable load testing in your ``settings.json``.  You can do this by opening settings.json and finding the ``loadTesting`` setting and setting it to ``true`` ie;

```
"loadTesting":true,
```

WARNING:  This will dramatically reduce the security of your Etherpad instance, you should disable this setting once your load testing is complete.

We provide load testing tools to load test your Etherpad instance. Visit the [Etherpad Load Testing Tool](https://github.com/JohnMcLear/etherpad-load-test).

