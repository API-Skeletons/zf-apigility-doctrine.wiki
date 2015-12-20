A query provider returns an instance of a querybuilder.  This querybuilder is used to fetch the data to be acted on.  In order to verify the current user has authorization to act on this data add joins to the querybuilder until the user is authenticated.  For instance if a User can edit a UserAlbum record referenced to User then create a query builder like

```
$user = $authenticationService->getIdentity();

$queryBuilder = $this->getObjectManager()->createQueryBuilder();
$queryBuilder->select('row')
    ->from($entityClass, 'row')
    ->innerJoin('row.user', 'user')
    ->andwhere('user = :user')
    ->setParameter('user', $user)
    ;

return $queryBuilder;
```

This querybuilder will then be queried for the UserAlbum id and because the user is filtered for the current user only an authorized row will be returned.  Otherwise a 404 is sent indicating the current user doesn't have rights to know if the data they requested exists.

