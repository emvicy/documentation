# Installation

- [Get Emvicy](#get-emvicy)
  - [… using `composer`](#using-composer)
  - [… using `git clone`](#using-git-clone)
  - [… using `ddev` Auto-Installer](#using-git-clone)
- [Run](#run-emvicy)
- [Requirements](#Requirements)

**disclaimer**
- I do not accept responsibility for any damage, errors or anything whatsoever caused by running or using these scripts and Install Instructions
- You use these scripts and Install Instructions at your own risk.

---

<a id="get-emvicy"></a>
## Get Emvicy

there are several ways to get Emvicy - choose what you prefer.

- [… using `composer`](#using-composer)
- [… using `ddev` Auto-Installer](#using-git-clone)
- [… using `git clone`](#using-git-clone)

---

<a id="using-composer"></a>
### Get Emvicy using `composer`

_Installation_
~~~bash
composer create-project emvicy/emvicy:3.x-dev Emvicy_3.x-dev;
~~~

_during that setup you are being asked for a module name_  
~~~
================================================================================
# Enter Module name
# - at least 3 letters
# - up to 20 letters
# - a-zA-Z only

[Default]:
~~~
- press `<enter>` to accept "Default" as the module name
- or enter a custom module name

---

<a id="ddev"></a>
###  Get Emvicy Using `ddev` Auto-Installer

_🛈 This command installs Emvicy3 at the location where it gets called and configures and runs it as a `ddev` project._
~~~bash
bash <(curl -s https://emvicy.com/Installers/Emvicy_3.x_ddev.sh);
~~~
- for more Information about this Installer see <a href="https://github.com/emvicy/Installers?tab=readme-ov-file#Emvicy3ddev" target="_blank">https://github.com/emvicy/Installers?tab=readme-ov-file#Emvicy3ddev</a>

Find out more about <a href="https://ddev.com/" target="_blank">ddev</a> and how to install.
If you are not yet familiar with this great tool, I highly recommend that you take a look at it. It will make your development much easier.

---

<a id="using-git-clone"></a>
### Get Emvicy using `git clone`

clone the `3.x` repository branch - this way you have the possibility to perform updates that are available for this branch (requires `git` to be installed).
_command_  
~~~bash
git clone --branch 3.x https://github.com/Emvicy/Emvicy.git Emvicy_3.x;
~~~

[//]: # (- alternatively get Emvicy `3.x` **branch head**: https://github.com/Emvicy/Emvicy/archive/refs/heads/3.x.zip)

[//]: # (- alternatively get the **latest stable** Emvicy Release of Emvicy from <a href="https://github.com/Emvicy/Emvicy/releases/latest" target="_blank">`https://github.com/Emvicy/Emvicy/releases/latest`</a> _&#40;🛈 latest stable Releases may be relate on other branches than `3.x`&#41;_)

_cd into the root folder of Emvicy and run `emvicy`_  
~~~bash
cd Emvicy_3.x/; php emvicy;
~~~ 
- A new Environment config file `/.env` will be created automatically containing `MVC_ENV=develop` (see [/3.x/configuration#Environment](/3.x/configuration#Environment)). 
- The Auto-Installer begins to install all necessary files. (In case of errors, a text will prompt up showing details about what went wrong). This may take a moment.

_Example output_  
~~~bash
setup checking
• MVC_ENV is: develop
• User/Group from /public/index.php: admin1(1000) / admin1(1000)
• Installing required Main Application libraries via composer in Background with PID 84623. Please wait.
.......Installation completed.
~~~

---

<a id="run-emvicy"></a>
## Run 

_Start Emvicy's local development server (if not using ddev)._    
~~~bash
php emvicy serve
~~~

_Example output_  
~~~bash
emvicy@ueffing:/var/www/html$ php emvicy serve
/usr/bin/php8.6 -S 127.0.0.1:1969 -t ./public/
--------------------------------------------------------------------------------
[Mon Dec 28 15:02:38 2026] PHP 8.6.0 Development Server (http://127.0.0.1:1969) started
~~~


Now you can call your application in your web browser at <a href="http://127.0.0.1:1969" target="_blank">`http://127.0.0.1:1969`</a>.

_You should see this Frontend_  
![Emvicy Installation](/public/Emvicy/images/emvicy-installation.png)

---

<a id="Requirements"></a>
## Requirements

**Operating System**

- Linux
- binaries available: `sed, find, grep, mv, xargs, rm, ps`

**PHP**

- Version: `>=8.4`

You also need some PHP-Extensions installed and PHP-functions enabled as listed below.

_Example: how to install `PHP 8.5` with all required PHP Extensions on Ubuntu Linux_
~~~bash
sudo apt update
sudo apt install php8.5
sudo apt install php8.5-common php8.5-curl php8.5-mbstring php8.5-xml php8.5-zip php8.5-intl
~~~

_Required PHP Extensions_  

| Required Extension                                                                                      | Package           |
|--------------------------------------------------------------------------------------------------------|-------------------|
| Core, ctype, date, fileinfo, filter, iconv, json, Phar, posix, Reflection, session, SPL, standard, PDO | `php8.5-common`   |
| curl                                                                                                   | `php8.5-curl`     |
| mbstring                                                                                               | `php8.5-mbstring` |
| dom, SimpleXML                                                                                         | `php8.5-xml`      |
| zip                                                                                                    | `php8.5-zip`      |
| intl                                                                                                   | `php8.5-intl`     |

