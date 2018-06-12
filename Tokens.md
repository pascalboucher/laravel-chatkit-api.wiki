## Get token

Sometimes, it can be handy to access the token directly especially when working with Chatkit Client SDKs.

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