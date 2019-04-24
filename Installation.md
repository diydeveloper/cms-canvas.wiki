# INSTALLATION
## SERVER REQUIRMENTS
* PHP 5.5.9
* MySQL 5.0+
* Laravel 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, or 5.8
## INSTALLING CMS CANVAS
To install CMS Canvas 2.0 you will need to have a working install of Laravel 5.2 or Laravel 5.3. If you do not already have this see https://laravel.com/docs/5.3

Using the composer command line interface tool require the latest CMS Canvas stable package:

```
composer require diyphpdeveloper/cmscanvas:2.1.*
```

Create the MySQL CMS Canvas database either by using a database client or by using the following command on the command line of the MySQL server:

```
mysql -uroot -p -e "create database cmscanvas"
```

Note: Replace "root" with your database user. Also, the name of the database does not matter. In this example we are calling it "cmscanvas".

Update your laravel's install .env file or config/database.php to use the cmscanvas database:

```
...
DB_HOST=localhost
DB_DATABASE=cmscanvas
DB_USERNAME=root
DB_PASSWORD=root
...
```
## QUICK START
Once Composer has installed or updated you will need to register CMS Canvas with Laravel itself. Open up config/app.php and find the providers key, towards the end of the file, and add the following just prior to the application service providers:

```
'providers' => [
    ...
        CmsCanvas\Providers\CmsCanvasServiceProvider::class,
        CmsCanvas\Providers\RouteServiceProvider::class,
        CmsCanvas\Providers\EventServiceProvider::class,
        CmsCanvas\Providers\TwigBridgeServiceProvider::class,
        Collective\Html\HtmlServiceProvider::class,
        Intervention\Image\ImageServiceProvider::class,

        /*
         * Application Service Providers...
         */
    ...
],
```

Now find the alliases key, again towards the end of the file, and add the following to the end:

```
'aliases' => [
    ... 
        'Admin'     => CmsCanvas\Support\Facades\Admin::class,
        'Content'   => CmsCanvas\Support\Facades\Content::class,
        'Theme'     => CmsCanvas\Support\Facades\Theme::class,
        'StringView' => CmsCanvas\Support\Facades\StringView::class,
        'Form'      => Collective\Html\FormFacade::class,
        'HTML'      => Collective\Html\HtmlFacade::class,
        'Twig'      => TwigBridge\Facade\Twig::class,
],
```
Update the providers array in config/auth.php to use CMS Canvas's user model:

```
'providers' => [
    'users' => [
        'driver' => 'eloquent',
        'model' => CmsCanvas\Models\User::class,
    ],
],
```
Now that config/app.php and config/auth.php is configured, use Artisan to add CMS Canvas's templates and configs:
```
php artisan vendor:publish
```
Next use Artisan to create CMS Canvas's database tables:
```
php artisan migrate
```
Populate the database tables with the default data required for CMS Canvas to run:
```
php artisan db:seed --class="CmsCanvas\Database\Seeds\DatabaseSeeder"
```
Make the following directories writable:
```
chmod 777 public/diyphpdeveloper/cmscanvas/thumbnails
chmod 777 public/diyphpdeveloper/cmscanvas/uploads
```
Finally, remove any root (home page) routes from app/Http/routes.php (Laravel 5.2) or routes/web.php (Laravel 5.3)
```
// app/Http/routes.php (Laravel 5.2) or routes/web.php (Laravel 5.3)
// The following is an example of what to remove:
- Route::get('/', function () {
-     return view('welcome');
- });
```
To access the admin panel go to your web browser and visit:

http://yourdomain.com/sitemin \
Email: admin@domain.com \
Password: password \

**Once you are logged in the first thing you should do is change your email and password!!!**