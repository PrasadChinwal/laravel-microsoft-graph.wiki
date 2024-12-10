- Get all licenses for a user [Documentation](https://learn.microsoft.com/en-us/graph/api/user-list-licensedetails?view=graph-rest-1.0&tabs=http)

```php
use PrasadChinwal\MicrosoftGraph\Facades\MicrosoftGraph;
$licenses = MicrosoftGraph::users()->withEmail('xxx@xxx.xxx.xxx')->getLicenses();
dd($licenses);
```

<details>
    <summary>Response</summary>

```php
Illuminate\Support\Collection {#675 ▼ // routes/graph.php:35
  #items: array:1 [▼
    0 => 
PrasadChinwal\MicrosoftGraph\Response\LicenseDto
\
License {#648 ▼
      #_additional: []
      #_dataContext: null
      +id: "2XXXXXXXXXXXXXX"
      +skuId: "XXXXXXXXXXXXXXX"
      +skuPartNumber: "XXXXPACK_XXXXXXXXX"
      +servicePlans: 
PrasadChinwal\MicrosoftGraph\Response\LicenseDto
\
ServicePlanCollection {#729 ▼
        #items: array:28 [▶]
        #escapeWhenCastingToString: false
      }
    }
  ]
  #escapeWhenCastingToString: false
}
```
</details>


- Add/Remove License [Documentation](https://learn.microsoft.com/en-us/graph/api/user-assignlicense?view=graph-rest-1.0&tabs=http)

- Add new license
```php
use PrasadChinwal\MicrosoftGraph\Facades\MicrosoftGraph;
use PrasadChinwal\MicrosoftGraph\Builder\License\NewLicense;
use PrasadChinwal\MicrosoftGraph\Builder\License\NewLicenseCollection;
use PrasadChinwal\MicrosoftGraph\Builder\License\AssignLicenseBuilder;


$addLicenses = NewLicense::make(disabledPlans: [], skuId: 'SKU_ID_TO_ADD');
$licenses = NewLicenseCollection::make([$addLicenses]);

// OR if you have multiple licenses to add
$license1 = NewLicense::make(disabledPlans: [], skuId: 'SKU_ID_TO_ADD');
$license2 = NewLicense::make(disabledPlans: [], skuId: 'SKU_ID_TO_ADD');
$licenses = NewLicenseCollection::make([$license1, $license2]);

$licenseBuilder = AssignLicenseBuilder::make(newLicenseCollection: $licenses, removeLicenses: []);
$data = MicrosoftGraph::users()->withEmail('xxx@xxxxx.xxx.xxx')->assignLicense($licenseBuilder);
dd($data);
```

<details>
    <summary>Response</summary>

```php
PrasadChinwal\MicrosoftGraph\Response\User\User {#652 ▼ // routes/graph.php:45
  #_additional: []
  #_dataContext: null
  +businessPhones: []
  +displayName: "xxxx"
  +givenName: "xxxxxx"
  +jobTitle: null
  +mail: "xxxx@xxxx.xxxxx"
  +mobilePhone: null
  +officeLocation: null
  +preferredLanguage: null
  +surname: "xxxxxx"
  +userPrincipalName: "xxxxxx@xxxxx.xxxx.xxxxx"
  +id: "XXXXXXXXXXX"
}
```
</details>

- Remove License

```php
use PrasadChinwal\MicrosoftGraph\Facades\MicrosoftGraph;
use PrasadChinwal\MicrosoftGraph\Builder\License\NewLicense;
use PrasadChinwal\MicrosoftGraph\Builder\License\NewLicenseCollection;
use PrasadChinwal\MicrosoftGraph\Builder\License\AssignLicenseBuilder;

$removeLicenses = NewLicense::make(disabledPlans: [], skuId: 'SKU_ID_TO_REMOVE');
$licenses = NewLicenseCollection::make([$removeLicenses]);

// OR if you have multiple licenses to add
$license1 = NewLicense::make(disabledPlans: [], skuId: 'SKU_ID_TO_REMOVE');
$license2 = NewLicense::make(disabledPlans: [], skuId: 'SKU_ID_TO_REMOVE');
$licenses = NewLicenseCollection::make([$license1, $license2]);

$licenseBuilder = AssignLicenseBuilder::make(newLicenseCollection: $licenses, removeLicenses: ['SKU_ID_TO_REMOVE', 'SKU_ID_TO_REMOVE']);
$data = MicrosoftGraph::users()->withEmail('xxx@xxxxx.xxx.xxx')->assignLicense($licenseBuilder);
dd($data);
```

<details>
    <summary>Response</summary>

```php
PrasadChinwal\MicrosoftGraph\Response\User\User {#652 ▼ // routes/graph.php:45
  #_additional: []
  #_dataContext: null
  +businessPhones: []
  +displayName: "xxxx"
  +givenName: "xxxxxx"
  +jobTitle: null
  +mail: "xxxx@xxxx.xxxxx"
  +mobilePhone: null
  +officeLocation: null
  +preferredLanguage: null
  +surname: "xxxxxx"
  +userPrincipalName: "xxxxxx@xxxxx.xxxx.xxxxx"
  +id: "XXXXXXXXXXX"
}
```
</details>