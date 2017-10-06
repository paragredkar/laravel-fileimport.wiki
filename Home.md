Welcome to the laravel-fileimport wiki!


1) In composer.json file, add the following configuration
a) "repositories": [
       {
           "type": "git",
           "name": "laravel-fileimport",
           "url": "https://github.com/paragredkar/laravel-fileimport.git"
       }
     ],


b) under autoload add psr4 entries
` "psr-4": {`
             `"App\\": "app/",`
             `"Ajency\\Ajfileimport\\": "packages/ajency/ajfileimport/src"`
         `}`

So For ex. your autoload might look something like this
 
` "autoload": {`
         `"classmap": [`
            `.....`
            `....`
         `],`
         `"psr-4": {`
             `"App\\": "app/",`
             `"Ajency\\Ajfileimport\\": "packages/ajency/ajfileimport/src"`
         `}`
     `},`
 
c) under require add

` "require": {`
 `.....`
 `.....`
 `"paragredkar/laravel-fileimport": "^1.0"`
 `},`



2) In config/app.php add import provider entry as follows
>` /** Aj laravel import Package Service Providers */       >`
 `Ajency\Ajfileimport\AjFileImportServiceProvider::class,`


For ex. your app.php might have 

>` 'providers' => >[`
`......>....,`
`....>........,`
`>............,`
`/** Aj laravel import Package Serv>ice Providers */ `
`Ajency\Ajfileimport\AjFileImportSe>rviceProvider::class,`
`],`



`run composer update`