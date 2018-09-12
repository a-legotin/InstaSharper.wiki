# Frequently Asked Question

- [Checkpoint required](#checkpoint-required)
- [User must be authenticated exception](#user-must-be-authenticated)
- [I got sentry block! What can I do to unblock account](#how-to-unblock-account-from-sentry-block)
- [How can I debug?](#how-to-debug)
- [I have no idea how to get into this project?](#where-to-find-samples)
- [Where I can get latest version of library?](#versions-of-that-library)

### checkpoint, challenge, feedback required

If you get `checkpoint_required` and others - means this IG services detected unusual activity from your account and don't trust
that you are Owner of account. You need to prove that.
Try to do:
1. Login to IG website and pass checkpoint.
2. Login on your mobile device using official app.

You must use the same IP address as you used to pass checkpoint.
**Possibility to pass checkpoint automatically, using this library, will not be implemented.**


### user must be authenticated

If you get "user must be authenticated" exception - perform Login() action so that user will be authenticated. It must be done once, authentication info have same lifetime with API instance

### how can I set up proxy?

[Check this out](https://github.com/a-legotin/InstaSharper/wiki/How-to-use-library-features#set-up-proxy)

### what is IResult<T> and why do you have to use it

----

```c#
    /// <summary>
    /// IResult - common return type for library public methods, can contain some additional info like: Exception details, Instagram response type etc.
    /// </summary>
    /// <typeparam name="T">Return type</typeparam>
    public interface IResult<out T>
````

----

I found this approach suitable for projects like this one. Please check ask google for such info first: 
- [Stackoverflow #1](http://stackoverflow.com/questions/4909567/return-type-iresultt)
- [Stackoverflow #2](http://stackoverflow.com/questions/20187319/why-this-in-code-iresulth)

### how to unblock account from sentry block

1) Go to Instagram Web site account settings
2) Block you account temporarily
3) Wait couple hours
4) Login from your Instagram mobile application and you good to go now with this API

### how to debug

1) [click](https://msdn.microsoft.com/en-us/library/y740d9d3.aspx)
2) Investigate debug mesage reported by library:
![](https://i.imgur.com/beCV0cw.png)
3) Setup proper instance and investigate collected logs:
![](https://i.imgur.com/1psB5sH.png)

### where to find samples

This project includes [Demo samples](https://github.com/a-legotin/InstaSharper/tree/develop/InstaSharper.Examples), [Tests project](https://github.com/a-legotin/InstaSharper/tree/develop/InstaSharper.Tests/Endpoints) and [Wiki page](https://github.com/a-legotin/InstaSharper/wiki/How-to-use-library-features) - most used cases are covered.

### versions-of-that-library

Most stable version available at [nuget](https://www.nuget.org/packages/InstaSharper/), latest DEV version (always latest build) at [myget](https://www.myget.org/feed/instasharper-develop/package/nuget/InstaSharper)
