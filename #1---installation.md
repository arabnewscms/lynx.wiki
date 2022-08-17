
# installation 
to install official version run this command
```
$ composer require phpanonymous/lynx
```
or if you want use main-dev
```
$ composer require phpanonymous/lynx:dev-main
```
then publish the file localization file en,ar and phpunit.xml
```
php artisan vendor:publish --provider="Lynx\LynxProvider"
```
or choose from publish list
[*] Provider: Lynx\LynxProvider
```
php artisan vendor:publish
```
