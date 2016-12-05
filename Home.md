**Frequently Asked Questions:** [F.A.Q.](https://github.com/a-legotin/InstagramAPI/wiki/FAQ)

## Installation
#### Add sources to project
#### Reference dll
#### Reference from nuget

## Constructor
#### Create API instance, can be used as singletone in your application

```c#
var api = new InstaApiBuilder()
                .UseLogger(new SomeLogger())
                .UseHttpClient(new SomeHttpClient())
                .SetUser(new UserCredentials(...You user...))
                .Build();
```

#### Set up proxy
```c#
 var httpHndler = new HttpClientHandler();
 httpHndler.Proxy = new MyProxy();
 var result = new InstaApiBuilder()
                .UseHttpClientHandler(httpHndler)
                .Build();
```
Where MyProxy - some implementation of IWebProxy, WebProxy, for example.