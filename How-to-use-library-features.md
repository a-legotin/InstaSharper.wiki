## Installation
#### Add sources to project
#### Reference dll
#### Reference from nuget

## Constructor
#### Create API instance, can be used as singletone in your application

```c#
var apiInstance = new InstaApiBuilder()
                .UseLogger(new SomeLogger())
                .UseHttpClient(new SomeHttpClient())
                .SetUser(new UserCredentials(...You user...))
                .Build();
```

#### Set up proxy
```c#
 var httpHndler = new HttpClientHandler();
 httpHndler.Proxy = new MyProxy();
 var apiInstance = new InstaApiBuilder()
                .UseHttpClientHandler(httpHndler)
                .Build();
```
Where MyProxy - some implementation of IWebProxy, WebProxy, for example.

#### How to set delay between requests (10 seconds in example)?
```c#
 var apiInstance = new InstaApiBuilder()
                .SetRequestDelay(TimeSpan.FromSeconds(10))
                .Build();
```

#### How can I do like media?
```c#
 apiInstance.LikeMediaAsync(mediaId);
```

#### How can I get comments on media and post new comment?
```c#
 apiInstance.GetMediaCommentsAsync(mediaId, maxPagesToLoad);
 apiInstance.CommentMediaAsync(mediaId, text);
```

#### How can I upload new photo post/story?
```c#
var mediaImage = new MediaImage
            {
                Height = 1080,
                Width = 1080,
                URI = new Uri(@"image.jpg", UriKind.Absolute).LocalPath
            };
var result = await apiInstance.UploadPhotoAsync(mediaImage, caption);
var anotherResult = await apiInstance.UploadStoryPhotoAsync(mediaImage, caption);
```
#### How to work with followers?
```c#
 apiInstance.GetUserFollowersAsync(username, maxPagesToLoad);
 apiInstance.FollowUserAsync(userId);
```

#### How to get friendship status?
```c#
 apiInstance.GetFriendshipStatusAsync(userPk);
```
