# Installation

- [Get Emvicy](#get-emvicy)
  - [… using `composer`](#get-emvicy-using-composer)
  - [… using `ddev` Auto-Installer](#get-emvicy-using-ddev-auto-installer)
  - [… using `git clone`](#get-emvicy-using-git-clone) 
- [Run](#run-emvicy)
- [Requirements](#Requirements)

---

_**🛈 disclaimer:** The [publisher](/imprint/) does not accept responsibility for any damage, errors or anything whatsoever caused by running or using these scripts and Install Instructions. You use these scripts and Install Instructions at your own risk._

---

<a id="get-emvicy"></a>
## Get Emvicy

there are several ways to get Emvicy - choose what you prefer.

<a id="get-emvicy-using-composer"></a>
### Get Emvicy using `composer`

~~~bash
# get stable Version …
composer create-project emvicy/emvicy Emvicy_3.x;

# … or get latest from branch
composer create-project emvicy/emvicy:3.x-dev Emvicy_3.x-dev;
~~~

- During that setup you are being asked for a module name. Press `<enter>` to accept "Default" as the module name or enter a custom module name

<a id="get-emvicy-using-ddev-auto-installer"></a>
###  Get Emvicy using `ddev` Auto-Installer

~~~bash
bash <(curl -s https://emvicy.com/Installers/Emvicy_3.x_ddev.sh);
~~~
- This installs Emvicy3 at the location where it gets called and configures and runs it as a <a href="https://ddev.com/" target="_blank" rel="nofollow">ddev</a> project.
- For more Information about this Installer see <a href="https://github.com/emvicy/Installers?tab=readme-ov-file#Emvicy3ddev" target="_blank">github.com/emvicy/Installers?tab=readme-ov-file#Emvicy3ddev</a>

<a id="get-emvicy-using-git-clone"></a>
### Get Emvicy using `git clone`

~~~bash
git clone --branch 3.x https://github.com/Emvicy/Emvicy.git Emvicy_3.x; \
cd Emvicy_3.x/; php emvicy;
~~~ 

---

A new Environment config file `/.env` will be created automatically containing `MVC_ENV=develop` (see [/3.x/configuration#Environment](/3.x/configuration#Environment)).

The Auto-Installer begins to install all necessary files. (In case of errors, a text will prompt up showing details about what went wrong). This may take a moment.

---

<a id="run-emvicy"></a>
## Run 

_Start Emvicy's local development server (if not using ddev)._    
~~~bash
php emvicy serve
~~~
- Now you can call your application in your web browser at <a href="http://127.0.0.1:1969" target="_blank">`http://127.0.0.1:1969`</a>.

_You should see this Frontend_  
![Emvicy Installation](/doc/3.x/getting-started/emvicy-installation.png)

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

