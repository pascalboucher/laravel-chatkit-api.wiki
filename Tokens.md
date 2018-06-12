## Get token
Generally, you won't need to generate the bearer token manually since it's handle for you automatically when authenticating with the `withUser` method.

But sometimes, it can be handy to access the token directly especially when working with the Chatkit Client SDKs.

So for those moments, you can use the following.

```
@param  string $userId
@return array
```

**Example** 

```
$token = Chatkit::getToken($userId);
```
OR for a sudo token
```
$token = Chatkit::getSudoToken($userId);

// this also works

$token = Chatkit::getToken($userId, true);
```

[Api reference](https://docs.pusher.com/chatkit/reference/javascript#tokenprovider)