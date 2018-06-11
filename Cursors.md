## Shortcuts
[Set a Cursor](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Cursors#set-a-cursor) - [Get a Cursor](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Cursors#get-a-cursor) - [Get Cursors by User](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Cursors#get-cursors-by-user) - [Get Cursors by Room](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Cursors#get-cursors-by-room)

## Set a Cursor

```
@param  int $roomId
@param  string $userId
@param  int $position
@return \Chess\Chatkit\Models\Cursor
```

`position` (integer|required): The message ID that the user has read up to

**Example** 

```
$room = new \Chess\Chatkit\Models\Room($roomId);

$cursor = $room->user($userId)->cursors()->position($position);
```

[Api reference](https://docs.pusher.com/chatkit/reference/cursors#set-a-cursor)

## Get a Cursor

```
@param  int $roomId
@param  string $userId
@return \Chess\Chatkit\Models\Cursor
```

**Example** 

```
$room = new \Chess\Chatkit\Models\Room($roomId);

$cursor = $room->user($userId)->cursors()->first();
```

[Api reference](https://docs.pusher.com/chatkit/reference/cursors#get-a-cursor)

## Get Cursors by User

```
@param  string $userId
@return \Illuminate\Support\Collection
```

**Example** 

```
$user = new \Chess\Chatkit\Models\User($userId);

$cursors = $user->cursors()->get();
```

[Api reference](https://docs.pusher.com/chatkit/reference/cursors#get-cursors-by-user)

## Get Cursors by Room

```
@param  int $roomId
@return \Illuminate\Support\Collection
```

**Example** 

```
$room = new \Chess\Chatkit\Models\Room($roomId);

$cursors = $room->cursors()->get();
```

[Api reference](https://docs.pusher.com/chatkit/reference/cursors#get-cursors-by-room)
