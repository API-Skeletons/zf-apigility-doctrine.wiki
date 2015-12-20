When a POST is called a QueryCreateFilter will validate the current user has authorization to add the data 
and add any data needed to give attribution to the current user.  For an entity with a foreign key relationship to user you will not include `user` in the fields but add it when the QueryCreateFilter is ran:

```
$user = $id = $authenticationService->getIdentity();

$data->user = $user;
```

You may also run any preparatory code too.  This is code which is not ran the the DoctrineEvent::PrePersist such as making room for a new range within a calendar.    