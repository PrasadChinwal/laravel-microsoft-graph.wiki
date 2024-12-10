- Get users: [Documentation](https://learn.microsoft.com/en-us/graph/api/user-list?view=graph-rest-1.0&tabs=http)
  Retrieves all the users.
    
```php
use PrasadChinwal\MicrosoftGraph\Facades\MicrosoftGraph;

$graph = MicrosoftGraph::users()->get();
dd($graph);
```
<details>
  <summary>Response</summary>

   ```php
   Illuminate\Support\Collection {#668 ▼ // routes/graph.php:13
   #items: array:100 [▼
    0 => PrasadChinwal\MicrosoftGraph\Response\User\User {#663 ▼
      #_additional: []
      #_dataContext: null
      +businessPhones: []
      +displayName: "XXXXXXX"
      +givenName: null
      +jobTitle: null
      +mail: null
      +mobilePhone: null
      +officeLocation: null
      +preferredLanguage: null
      +surname: null
      +userPrincipalName: "XXXXXX"
      +id: "XXXXXXXX"
    }
```
</details>


- Get user from ID: [Documentation](https://learn.microsoft.com/en-us/graph/api/user-get?view=graph-rest-1.0&tabs=http)
  Retrieves a user from principalName.
    
```php
$graph = MicrosoftGraph::users()->find('abc@user.com');
dd($graph);
```
<details>
  <summary>Response</summary>

  ```php
  PrasadChinwal\MicrosoftGraph\Response\User\User {#644 ▼ // routes/graph.php:17
  #_additional: []
  #_dataContext: null
  +businessPhones: array:1 [▶]
  +displayName: "XXXX"
  +givenName: "XXXXX"
  +jobTitle: "XXXXX"
  +mail: "XXXX@XX.XXX"
  +mobilePhone: null
  +officeLocation: null
  +preferredLanguage: null
  +surname: "Chinwal"
  +userPrincipalName: "XX@XXX.XXX.XXX"
  +id: "1xXXXXXaaaXXX"
}
  ```
</details>

- Update user [Documentation](https://learn.microsoft.com/en-us/graph/api/user-update?view=graph-rest-1.0&tabs=http)

```php
use PrasadChinwal\MicrosoftGraph\Builder\User\User;

$user = new User();
$user->usageLocation = 'US';
$response = MicrosoftGraph::users()->update('XXXXX@XXXX.XXX.XXXX', $user);

dd($response);
```

> Returns `true` or `false`.