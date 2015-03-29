Sqwack is boxed into Phar through [box](http://box-project.org/) command.

## Install box as a phar executable

````sh
curl -LSs https://box-project.github.io/box2/installer.php | php
````

*on a mac through homebrew*

````sh
brew install box
````

## php configuration

php.ini directive phar.readonly must be defined to 0

Search 
````ini
[Phar]
; http://php.net/phar.readonly
phar.readonly = Off
````
and edit phar.readonly = Off ; remember to remove semi-column