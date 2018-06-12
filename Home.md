## Usage

Include the Facade class at the top of your file

```
use Chatkit;
```

After that, authenticate your user with the api

```
Chatkit::withUser($userId);
```

Some api calls require a sudo token. You can easily authenticate has a sudo user like this.

```
Chatkit::withSudoUser($userId);
``` 

That's it. You can now build something amazing.

**Example**

```
Route::get('chatkit/api/get-user', function () {
    Chatkit::withUser($userId);

    $chatkitUser = Chatkit::users()->show($chatkitUserId);

    dd($chatkitUser);
});
```

## Contents

- [Users](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users)
  - [Creating a User](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users#creating-a-user-sudo)
  - [Batch Creating Users](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users#batch-creating-users-sudo)
  - [Get User](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users#get-user)
  - [Get Users](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users#get-users)
  - [Get Users by IDs](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users#get-users-by-ids)
  - [Updating a User](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users#updating-a-user) 
  - [Deleting a User](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users#deleting-a-user-sudo)
  - [Get User Rooms](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users#get-user-rooms)
  - [Join a Room](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users#join-a-room)
  - [Leave a Room](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Users#leave-a-room)

- [Rooms](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Rooms)
  - [Create a Room](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Rooms#create-a-room)
  - [Fetch a Room](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Rooms#fetch-a-room) 
  - [Fetch Rooms](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Rooms#fetch-rooms) 
  - [Delete a Room](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Rooms#delete-a-room) 
  - [Update a Room](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Rooms#update-a-room) 
  - [Add Users](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Rooms#add-users) 
  - [Remove Users](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Rooms#remove-users)

- [Messages](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Messages)
  - [Sending Messages](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Messages#sending-messages) 
  - [Fetch Messages From a Room](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Messages#fetch-messages-from-a-room) 
  - [Typing Indicators](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Messages#typing-indicators)

- [Roles & Permissions](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Roles-&-Permissions)
  - [Get Roles](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Roles-&-Permissions#get-roles) 
  - [Deleting a Role](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Roles-&-Permissions#deleting-a-role) 
  - [Setting a User Role](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Roles-&-Permissions#setting-a-user-role) 
  - [Get User Roles](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Roles-&-Permissions#get-user-roles)       
  - [Delete User Role](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Roles-&-Permissions#delete-user-role) 
  - [Get Role Permissions](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Roles-&-Permissions#get-role-permissions) 
  - [Add Role Permissions](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Roles-&-Permissions#add-role-permissions) 
  - [Remove Role Permissions](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Roles-&-Permissions#remove-role-permissions)

- [Files](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Files)
  - [Get File](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Files#get-file) 
  - [Post File](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Files#post-file) 
  - [Delete File](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Files#delete-file) 
  - [Delete User Files](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Files#delete-user-files)

- [Cursors](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Cursors)
  - [Set a Cursor](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Cursors#set-a-cursor) 
  - [Get a Cursor](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Cursors#get-a-cursor) 
  - [Get Cursors by User](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Cursors#get-cursors-by-user) 
  - [Get Cursors by Room](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Cursors#get-cursors-by-room)

[Tokens](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Tokens)

[Caching](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Caching)

[Middlewares](https://github.com/pascalboucher/laravel-chatkit-api/wiki/Middlewares)

> The goal of this package is to extends the capacity of the official [PHP SDK](https://github.com/pusher/chatkit-server-php) and give access to the entire api functionalities with a clean laravel-like syntax. 

> The official pusher chatkit api documentation can be found [here](https://docs.pusher.com/chatkit/reference/api).

