- Get user photo [Documentation](https://learn.microsoft.com/en-us/graph/api/profilephoto-get?view=graph-rest-1.0&tabs=http#http-request)

```php
use PrasadChinwal\MicrosoftGraph\Facades\MicrosoftGraph;
$image = MicrosoftGraph::users()->withEmail('abc@xxx.xxx.xxx')->getPhoto('48', '48');
dd($image);
```
> Returns Base 64 string. Can be used in image tag as:

```html
<img src="data:image/png;base64, {{ base64_encode($image) }}" alt="Profile Photo"/>
```

- Update user photo [Documentation](https://learn.microsoft.com/en-us/graph/api/profilephoto-update?view=graph-rest-1.0&tabs=http)

```php
$image = file_get_contents('path_to_your_image/your_photo.jpeg');
$image = MicrosoftGraph::users()->withEmail('abx@xxx.xxxx.xxx')->updatePhoto($image);
dd($image);
```
> On Success returns base 64 of image
```html
<img src="data:image/png;base64, {{ base64_encode($image) }}" alt="Profile Photo"/>
```
