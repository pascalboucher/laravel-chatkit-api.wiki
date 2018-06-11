## Set the Cache

> This is an optional feature

The client uses a Laravel Filesystem cache strategy by default. 

You can override this with your preferred Laravel cache store:

```
Chatkit::setCache(Cache::store('redis'));
```