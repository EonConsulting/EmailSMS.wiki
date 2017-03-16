## Step 1 - Installation:

### Step 1.1

Install Laravel framework. The following command will install the latest version of Laravel with the project name LaravelDefault.

````

composer create-project laravel/laravel LaravelDefault

````

### Step 1.2

Download Zip from [EmailSMS Git repo](https://github.com/EonConsulting/EmailSMS).

## Step 2 - Configuration:

### Step 2.1

Create a folder called `"Packages"` inside of the root of the Laravel project.

### Step 2.2

Paste the folder from the Git repo (Step 1.2) inside the `Packages` folder.

### Step 2.3

Inside the root Laravel project, open the composer.json file.
In that file, look for: 

````

"autoload" : {
    "psr-4": {
        ...

````

Inside of the `psr-4` tag, load the following: 

````

"EONConsulting\\PHPStencil\\": "Packages/EmailSMS/src"
"EONConsulting\\LaravelLTI\\": "Packages/LaravelLTI/src/"
````

### Step 2.4 - Use as a global function instead of by namespace (Optional) 

Under the `psr-4` but still inside of the `autoload` if the array `files` does not exist, create it like this:

````

"files": [
    ...
]

````

And enter into it:

````

"Packages/EmailSMS/src/Http/helpers.php"

````

### Step 2.5 -
Inside the  composer.json file look for:


````

"require" : {
  
        ...

````

And enter into it:

````

        "guzzlehttp/guzzle": "~6.0",
        "nexmo/client": "@beta",
        "nexmo/laravel": "1.0.0-beta3",
        "shvetsgroup/laravel-email-database-log": "*"

````





## Step 3 - Registering the Service Provider

### Step 3.1

Open up `config/app.php`. In the `providers` array, enter the following:

````

EONConsulting\PHPStencil\PHPStencilServiceProvider::class,
Nexmo\Laravel\NexmoServiceProvider::class,
ShvetsGroup\LaravelEmailDatabaseLog\LaravelEmailDatabaseLogServiceProvider::class,
EONConsulting\LaravelLTI\LaravelLTIServiceProvider::class,


````

### Step 3.2

In the same file, in the `aliases` array, enter:

````

'EmailSMS' => \EONConsulting\PHPStencil\src\Facades\PHPStencil::class,
'Nexmo' => \Nexmo\Laravel\Facade\Nexmo::class,
'EmailLogger'=> \ShvetsGroup\src\ShvetsGroup\LaravelEmailDatabaseLog\EmailLogger::class,
'LaravelLTI'=>EONConsulting\LaravelLTI\Facades\LaravelLTI::class,


````

## Step 4 - Tsugi

To be able to use the tsugi, the `APP_URL` in your `env` file needs to be correct. So change it to the URL you are using for your testing environment.

## Step 5 - The Finale

In the command line / terminal, enter the following command in the root of the Laravel project:

````

composer dump-autoload -o

````

## Migrations

We have included a `dummy_table` in the database for testing purposes. To have access to the migrations, you will need to perform the following commands:

````

php artisan vendor:publish
php artisan migrate

````

## Testing

Let's see this in action. Go to `routes/web.php` and where it says `return view('welcome');` replace that with 

````

echo PHPStencil::output(); 
// or
echo phpstencil()->output(); // if you did step 2.4
 
 ````
 
 To test this out, go to the URL for this Laravel site.
 
 You should now see the result "Hello World" being printed out to the screen.


## Configuration Files
All of the configuration files for the SMS- Email App are stored in the config directory. Each option is documented, so feel free to look through the files and get familiar with the options available to you.
## Directory Permissions
After installing the SMS-Email App you may need to configure some permissions. Directories within the storage and the bootstrap/cache directories should be writable by your web server or The component will not run. If you are using the Homestead virtual machine, these permissions should already be set.
## Application Key
The next thing you should do after installing the Component is set your application key to a random string. You can archive this by the following command within the directory of the application php artisan key:generate command.
Typically, this string should be 32 characters long. The key can be set in the .env environment file. If you have not renamed the .env.example file to .env, you should do that now. If the application key is not set, your user sessions and other encrypted data will not be secure!
