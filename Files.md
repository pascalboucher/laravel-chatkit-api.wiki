## Shortcuts
[Get File](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Files#get-file) - [Post File](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Files#post-file) - [Delete File](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Files#delete-file) - [Delete User Files](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Files#delete-user-files)

## Get File

```
@param  int $roomId
@param  string $fileName
@return \Chess\Chatkit\Models\File
```

**Example** 

```
$room = new \Chess\Chatkit\Models\Room($roomId);

$file = $room->file($fileName)->first();
```

[Api reference](https://docs.pusher.com/chatkit/reference/files-api#get-file)

## Post File

```
@param  int $roomId
@param  string $userId
@param  string $fileName
@param  string $pathToFile
@return \Chess\Chatkit\Models\File
```
The `fileName` parameter allows the following characters: `A-Z, a-z, 0-9, ., _, -.`

**Example** 

```
$room = new \Chess\Chatkit\Models\Room($roomId);

$file = $room->user($userId)->file($fileName)->add($pathToFile);
```

[Api reference](https://docs.pusher.com/chatkit/reference/files-api#post-file)

## Delete File

```
@param  int $roomId
@param  string $fileName
@return bool
```

**Example** 

```
$room = new \Chess\Chatkit\Models\Room($roomId);

$deleted = $room->file($fileName)->delete();
```

[Api reference](https://docs.pusher.com/chatkit/reference/files-api#delete-file)

## Delete User Files

```
@param  string $userId
@param  string $fileName
@return bool
```

**Example** 

```
$user = new \Chess\Chatkit\Models\User($userId);

$deleted = $user->file($fileName)->delete();
```

[Api reference](https://docs.pusher.com/chatkit/reference/files-api#delete-user-files)