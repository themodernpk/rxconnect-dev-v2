# vaahcms-ready
> VaahCms Pre-configured and ready to install

Please consider starring the project to show your :heart: and support.

## Steps to configure from this repository

#### Step 1:
Clone the repository

#### Step 2:
Open `vaahcms.json` file at root folder and update following:

```json
"environments": {
...
        "local": {
            "env_file": ".env.local",
            "app_url": "http://localhost//rxconnect-dev/public/"
        },
...
```

To be continue...


## Steps for Fresh Install

#### Step 1:
Clone the repository

#### Step 2:
Rename `.env.example` to `.env` if `.env` does not exit

#### Step 3:
Run following command:
```bash
composer install
```

#### Step 4:
Publish VaahCms Assets:
```bash
php artisan vendor:publish --provider="WebReinvent\VaahCms\VaahCmsServiceProvider" --tag=assets --force
```

#### Step 5:
Then visit following url to setup the CMS:
```bash
<base-url>/public/vaahcms/setup
```

#### Step 5.5 
If you get an error relating to `Symfony\Component\Translation\Translator::addResource()`, then 
1. go to 
```
vendor/symfony/translation/Translator.php
```

2. Find `addResource` method, and change the argument type for `$resource` from `mixed` to `array`
   ##### Before
   ```php
    public function addResource(string $format, mixed $resource, string $locale, string $domain = null) 
   ``` 
   ##### After
   ```php
    public function addResource(string $format, array $resource, string $locale, string $domain = null 
   ```
   
#### Step 6:
Once the setup is complete, login to backend control panel:
```bash
<base-url>/public/backend
```

And enable `RxConnect` & `RxDTC` modules by visiting:
```bash
<base-url>/public/backend#/vaah/modules/?page=1
``` 

And enable `ThemeRxConnect` theme by visiting:
```bash
<base-url>/public/backend#/vaah/themes/?page=1
``` 

#### Step 7:
Now you need to publish the language string, so visit:
```bash
<base-url>/public/backend#/vaah/settings/localization
```

And click `Generate Language Files`

#### Step 8:
Update the RxConnect Emails in applicable `env` file
```dotenv
RX_NEW_ACCOUNT_EMAIL=newaccount@synergeyes.com
RX_NO_REPLY_EMAIL=no-reply@synergeyes.com
RX_REBATE_EMAIL=rebates@synergeyes.com
```

#### Step 9
- Open `VaahCms/Themes/ThemeRxConnect` directory in terminal
- Run 
  ```bash 
  npm install
  ```
*****
## Enable HotReload for `ThemeRxConnect`
Edit the applicable `env` file, in this project edit `.env.local` and add following:
```dotenv
APP_THEME_RXCONNECT_ENV=LOCAL
```



*****
## Enable HotReload for `RxConnect` Module
Edit the applicable `env` file, in this project edit `.env.local` and add following:
```dotenv
APP_MODULE_RXCONNECT_ENV=LOCAL
```



*****
## Steps For Doing Testing Through Laravel Dusk

#### Step 1:
Your system should have the PhpStorm. It you do not have just download from the link [PhpStrom](https://www.jetbrains.com/phpstorm/download/#section=windows).

#### Step 2:
Then for testing, you should add the `laravel/dusk` Composer dependency to your project:<br> 
`composer require --dev laravel/dusk`

#### Step 3:
After installing the Dusk package, run the dusk:install Artisan command: 
or
if you get errors like:
```shell
Facebook\WebDriver\Exception\UnknownServerException: unknown error: cannot find Chrome binary
```

`php artisan dusk:install`

#### Step 4:
 It is very important also to manage the **ChromeDriver Installations** also the chromedriver should support the chrome version<br>
For this after installing the chrome driver run the following step<br>
`php artisan dusk:chrome-driver 83`(write here the present version)

#### Step 5:
If you want to run it on the chrome browser, for this the headless option should be **disable** which is given under the **DuskTestCase.php** under the unit section.

#### Step 6:
To run your browser tests, use the dusk Artisan command:<br>
`php artisan dusk`<br>

Or for specific test<br>
`php artisan- php artisan dusk tests/Browser/put-your-test-hereTest.php`

#### Step 7:
If you want to run the test suit (it is a collection of test cases), for this you have to run the following command:<br>
`php artisan pest:dusk --group put-your-test-name`<br>

Example:
`php artisan pest:dusk --group LoginTest`<br>
`php artisan pest:dusk --group PlaceNewOrderTest`

For Windows:
`vendor\bin\pest --testsuite "Browser" --group LoginTest`


#### Step 8:
Or you can also filter out and run some specific test case like:<br>
`php artisan pest:dusk --group PlaceNewOrderTest-1` - for first test case<br>
`php artisan pest:dusk --group PlaceNewOrderTest-2` - for second test case and so on..

#### Step 9:
You can also run some specific group of test cases like:<br>
`php artisan pest:dusk --group automated` - for all the test cases which comes under the group automated etc.


### Test Case Naming Convention

A) If we write tests for a single class, we should name our test methods by using this formula

```text
[the name of the tested method]_[expected input / tested state]_[expected behavior]
```

B)  If we write tests for a single feature, we should name our test methods by using this formula:

```text
[the name of the tested feature]_[expected input / tested state]_[expected behavior]
```

Some Executing commands of RxConnect
For new account application-<br>
for test suit- `php artisan pest:dusk --group NewAccountApplicationTest`<br>
for all automated test cases- `php artisan pest:dusk --group automated`<br>
for all productions specific test cases- `php artisan pest:dusk --group production`<br>
for one single test case- `php artisan pest:dusk --group group-name`<br>

For user registration-<br>
`php artisan dusk tests/Browser/RegisterTest.php`<br>
`php artisan dusk tests/Browser/RegisterAccountNumber.php`<br>
`php artisan dusk tests/Browser/RegisterPin.php`<br>
`php artisan dusk tests/Browser/RegisterFirstName.php`<br>
`php artisan dusk tests/Browser/RegisterLastName.php`<br>
`php artisan dusk tests/Browser/RegisterEmail.php`<br>
`php artisan dusk tests/Browser/RegisterPassword.php`<br>

For login-<br>
`php artisan pest:dusk --group LoginTest`<br>

For forgot password-<br>
`php artisan dusk tests/Browser/ForgotPassword.php`<br>

For reset password-<br>
`php artisan dusk tests/Browser/ResetPassword.php`<br>

For dashboard-<br>
`php artisan dusk tests/Browser/DashboardButtons.php`<br>
`php artisan dusk tests/Browser/DashboardQuickLink.php`<br>

For place new order-<br>
`php artisan pest:dusk --group PlaceNewOrderTest`<br>

For place reorder-<br>
`php artisan dusk tests/Browser/ReorderByNewPatient.php`<br>
`php artisan dusk tests/Browser/ReorderDateandStatus.php`<br>
`php artisan dusk tests/Browser/ReorderSkuAndOtherFunction.php`<br>
`php artisan dusk tests/Browser/ReorderForDiffPatient.php`<br>
`php artisan dusk tests/Browser/ReorderForSamePatient.php`<br>
`php artisan dusk tests/Browser/ReorderEdit.php`<br>
`php artisan dusk tests/Browser/ReorderTest.php`<br>

For exchange order-<br>
`php artisan dusk tests/Browser/ExchangeOrderAddNewPatient.php`<br>
`php artisan dusk tests/Browser/ExchangeOrderForExistingPatient.php`<br>
`php artisan dusk tests/Browser/ExchangeLensDiffEyeOption.php`<br>
`php artisan dusk tests/Browser/ExchangeLensForSamePatient.php`<br>
`php artisan dusk tests/Browser/ExchangeLensForDiffPatient.php`<br>
`php artisan dusk tests/Browser/ExchangeEdit.php`<br>

For annual supply completion order-<br>
`php artisan dusk tests/Browser/AnnualSupplyCompletionPatientName.php`<br>
`php artisan dusk tests/Browser/AnnualSupplyCompletionButton.php`<br>
`php artisan dusk tests/Browser/AnnualSupplyCompletionSelect.php`<br>
`php artisan dusk tests/Browser/AnnualSupplyCForDiffEye.php`<br>
`php artisan dusk tests/Browser/AnnualSupplyCForSamePatient.php`<br>
`php artisan dusk tests/Browser/AnnualSupplyCForDiffPatient.php`<br>
`php artisan dusk tests/Browser/AnnualSupplyCompletionSkuDetail.php`<br>
`php artisan dusk tests/Browser/AnnualSupplyCExportSearch.php`<br>
`php artisan dusk tests/Browser/AnnualSupplyCEdit.php`<br>

For patients due for reorder-<br>
`php artisan dusk tests/Browser/PatientDuePatientName.php`<br>
`php artisan dusk tests/Browser/PatientDueSelectRowAndPagination.php`<br>
`php artisan dusk tests/Browser/PatientDueButtons.php`<br>
`php artisan dusk tests/Browser/PatientDueForDiffEyeOption.php`<br>
`php artisan dusk tests/Browser/PatientDueReorderForSamePatient.php`<br>
`php artisan dusk tests/Browser/PatientDueReorderForDiffPatient.php`<br>
`php artisan dusk tests/Browser/PatientDueForReorder.php`<br>

For parameters assertion-<br>
`php artisan dusk tests/Browser/HybridDuette.php`<br>
`php artisan dusk tests/Browser/HybridDuetteProgressiveCenterDistance.php`<br>
`php artisan dusk tests/Browser/HybridDuetteProgressiveCenterNear.php`<br>
`php artisan dusk tests/Browser/HybridDuetteMultifocal.php`<br>
`php artisan dusk tests/Browser/HybridUltraHealth.php`<br>
`php artisan dusk tests/Browser/HybridUltraHealthFC.php`<br>
`php artisan dusk tests/Browser/HybridSynergEyesA.php`<br>
`php artisan dusk tests/Browser/HybridSynergEyesMultifocal.php`<br>
`php artisan dusk tests/Browser/HybridSynergEyesKc.php`<br>
`php artisan dusk tests/Browser/HybridClearKone.php`<br>
`php artisan dusk tests/Browser/HybridSynergEyesPs.php`<br>
`php artisan dusk tests/Browser/HybridSynerEyesiDSingleVision.php`<br>
`php artisan dusk tests/Browser/HybridsynergEyesiDMFEDOF.php`<br>
`php artisan dusk tests/Browser/DailyDisposableSimplifEyes.php`<br>
`php artisan dusk tests/Browser/ScleralSynergEyesVsToric.php`<br>

For payments-<br>
`php artisan dusk tests/Browser/PaymentSearchBox.php`<br>
`php artisan dusk tests/Browser/PaymentButtons.php`<br>
`php artisan dusk tests/Browser/PaymentReference.php`<br>

For invoices-<br>
`php artisan dusk tests/Browser/InvoiceSearchBox.php`<br>
`php artisan dusk tests/Browser/InvoiceTypeAndStatus.php`<br>
`php artisan dusk tests/Browser/InvoiceSearchAllPossibility.php`<br>
`php artisan dusk tests/Browser/InvoiceButtons.php`<br>
`php artisan dusk tests/Browser/InvoiceDetailPage.php`<br>

For invoice & credits by patient-<br>
`php artisan dusk tests/Browser/IACBPFirstTwoSearchBox.php`<br>
`php artisan dusk tests/Browser/IACBPLastTwoSearchBox.php`<br>
`php artisan dusk tests/Browser/IACBPSkuAndPagination.php`<br>
`php artisan dusk tests/Browser/IACBPWithAllPossibleCondition.php`<br>

For calculator-<br>
`php artisan dusk tests/Browser/DuetteCalculator.php`<br>
`php artisan dusk tests/Browser/DuetteProgCenterDistance.php`<br>
`php artisan dusk tests/Browser/DuetteProgCenterNear.php`<br>
`php artisan dusk tests/Browser/SynergEyesiDSingleVision.php`<br>
`php artisan dusk tests/Browser/SynergEyesiDMFEDOF.php`<br>
`php artisan dusk tests/Browser/OrderLensWithoutLogin.php`<br>
`php artisan dusk tests/Browser/OrderLensWithLogin.php`<br>



## Form inputs: which contains all the locators

links-<br>
`https://v4.resolved.io/demo/form-inputs/`<br>

*****

## View Rxconnect Documentation on local system

- All documentation guide files for RxConnect will be in 
  ```
    docs/src/guide
  ```
- To view documentation with `VuePress` go to `docs` folder, open this folder in terminal and run the following command

  ```
    npm run dev
  ```


*****
---  
## ENVIRONMENT VARIABLES   
|Variable|Purpose|Where to find|   
|--|--|--|   
|FEDEX_TRACKING_URL|Tracking Url from fedex|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|UPS_TRACKING_URL|Tracking Url from UPS|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|USPS_TRACKING_URL|Tracking Url from USPS|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|RX_NEW_ACCOUNT_EMAIL|New account email|-|  
|RX_NO_REPLY_EMAIL|No Reply email|-|  
|RX_REBATE_EMAIL|rebate email|-|  
|GIFT_CARD_ENDPOINT|Endpoint for Amazon Gift Card API|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|GIFT_CARD_KEY|API key for Amazon Gift Card|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|GIFT_CARD_SECRET|API key secret for Amazon Gift Card|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|GIFT_CARD_PARTNER_ID|API Partner ID for Amazon Gift Card|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|GIFT_CARD_CA_ENDPOINT|Endpoint for Amazon Gift Card API in Canada|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|GIFT_CARD_CA_KEY|API key for Amazon Gift Card in Canada|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|GIFT_CARD_CA_SECRET|API key secret for Amazon Gift Card in Canada|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|GIFT_CARD_CA_PARTNER_ID|API Partner ID for Amazon Gift Card|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|GIFT_CARD_CA_CURRENCY|Currency Code of Canadian Dollar|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|USPS_USER_ID|User ID for USPS services|[Credentials](https://team.webreinvent.com/backend/collab/credentials/index)|  
|USPS_VERIFY_SSL|Boolean value to set SSL protocol| - |  
|USPS_ENV|environment for laravel USPS to run in (develop/staging/production) | - |  
|SENTRY_LARAVEL_DSN|DNS URL for Sentry|Project Settings in Sentry.com|  
|SENTRY_TRACES_SAMPLE_RATE| Specifies the percentage of collected transactions to send to Sentry.|a number between `0` (0% of errors sent) and `1` (100% of errors sent)|    
|DEVELOPMENT_ADMIN_IP|Allows access to a menu in backend for this IP, for developmental changes such running scripts to update product interests of all customers of a given country.|-|  
---

*****

## Some useful commands

#### Run Migration
```bash
php artisan migrate --path=VaahCms/Modules/RxConnect/Database/Migrations --env=local
```
#### Run Migration Reset
```bash
php artisan migrate:reset --path=VaahCms/Modules/RxConnect/Database/Migrations --env=local
```

#### Run Migration Fresh
```bash
php artisan migrate:fresh --path=VaahCms/Modules/RxConnect/Database/Migrations --env=local
```

#### Seed Database
```bash
php artisan db:seed --class=VaahCms\Modules\RxConnect\Database\Seeds\DatabaseTableSeeder --env=local
```

*****
## Notes to improve editor performance and git operations 

- To reduce indexing time mark the following folder as excluded (Select Folder > Right Click > Mark Directory as > Excluded)
    - <root-folder>/node_modules
    - <root-folder>/storage
    - <root-folder>/vendor
    - <root-folder>/VaahCms/Themes/ThemeRxConnect/node_modules

- Make sure these folders are in .gitignore
   ```text
    /.git/
    /.idea/
    /node_modules
    /vendor
    Homestead.json
    Homestead.yaml
    npm-debug.log
    yarn-error.log
    composer.lock
    package-lock.json
    yarn.lock
    .env.local
    
    *.log
    *.zip
    
    /database/migrations/*
    !/database/migrations/.gitkeep
    
    /database/seeds/*
    !/database/seeds/.gitkeep
    
    /storage/framework/sessions/*
    !/storage/framework/sessions/.gitkeep
    /storage/framework/views/*
    !/storage/framework/views/.gitkeep
    /storage/framework/cache/*
    !/storage/framework/cache/.gitkeep
   ```
- In <root-folder>/VaahCms/Themes/ThemeRxConnect/webpack.mix.js
    - comment the following lines (Uncomment following only when you need to compile these resources)
    ```js
      mix.sass('Resources/assets/sass/site.scss', output_theme_folder+'/css/all.css');
      mix.sass('Resources/assets/sass/custom.scss', output_theme_folder+'/css/custom.css').options({
          processCssUrls: false
      });
    ```
    - If all of your frontend changes are within the following folder
      <root-folder>/VaahCms/Themes/ThemeRxConnect/Vue/app
      Then comment the following line in webpack.mix.js
      ```js
            mix.js(source_vue_folder+"/public/public.js",  output_theme_folder+'/build/public.js');
      ```
    - If all of your frontend changes are within the following folder
       <root-folder>/VaahCms/Themes/ThemeRxConnect/Vue/public
       Then comment the following line in webpack.mix.js
       ```js
             mix.js(source_vue_folder+"/public/public.js",  output_theme_folder+'/build/app.js');
       ```
- Use 
    ```text
      npm run hot
    ```
  or
    ```text
      npm run watch-poll
    ```
  instead of
   ```text
      npm run dev
   ```
  or
  ```text
    npm run watch
  ```
  

*****
## Solutions for Common Errors
#### Undefined constant 'STDIN'
1. Go to public/index.php.
2. Add the following line at the top of the file
    ```php
       define('STDIN',fopen("php://stdin","r"));
    ```
    
    
#### Found issue in npm install 

```
npm install node-sass -g
npm rebuild node-sass -g
```

This should fix the issue.

---

#### Mail Error: Expected response code 250 but got code "552", with message "552 5.7.0 Message exceeded max message size of 10485760 bytes ↵""


This issue comes from `Mailer`. You just need to `upload small files` or remove `Attachment` from mail.

---

#### IF the module active/deactive is not working on the admin backend.
1. Take the backup of the currnet database.
2. Login to the CPANEL.
3. Open the terminal
4. Run `cd public_html`
5. Then run the following command:
    ```php
       php artisan migrate --path=VaahCms/Modules/RxConnect/Database/Migrations/ --env=production
       php artisan db:seed --class=VaahCms\\Modules\\RxConnect\\Database\\Seeds\\DatabaseTableSeeder --env=production
    ```
*****

## CPANEL 
### Install `sqlsrv` 
- Login to SSH using `root`
- Run `curl https://packages.microsoft.com/config/rhel/7/prod.repo > /etc/yum.repos.d/mssql-release.repo`
- Run `yum install msodbcsql17 unixODBC unixODBC-devel`
- Login to WHM > Module Installer > PHP PECL > Click Manager
- Search `sqlsrv` and install `pdo_sqlsrv`
- Search `sqlsrv` and install `sqlsrv`
- Visit `ConfigServer Security & Fireall > Configue Firewall`, Enter port `1433` in `TCP_IN` and `TCP_OUT` and Click on `Changes` then `Restart csf+lfd`
- It should be working now.


*****
## Setup AWS

#### SSH Connection
- Convert PPK file to .PEM file, read https://aws.amazon.com/premiumsupport/knowledge-center/convert-pem-file-into-ppk/ 
- Access ssh via `powershell` or `windows terminal`, read https://www.clickittech.com/aws/connect-ec2-instance-using-ssh/ 
```sh
ssh -i file.pem username@ip-address
```
#### Install PHP Packages
Login to SSH and run following command:
```sh
sudo yum install php73-php-gd
sudo yum install php73-php-pecl-zip
```

You can also search packages from following command:
```sh
sudo yum search <package-name>
```

You can also search package from https://pkgs.org/ website


Once the package is install add following line to, `php.ini` file:
```sh
extension=/opt/remi/php73/root/usr/lib64/php/modules/gd.so
```

Then restart Apache:
```sh
sudo systemctl restart httpd
```

If you get errors like following:
```shell script
Transaction check error:
  file /usr/lib64/libzip.so.5 from install of libzip5-1.7.1-1.el7.remi.x86_64 conflicts with file from package libzip-1.3.2-1.amzn2.0.1.x86_64
```

Then you need to remove:
```shell script
sudo yum remove libzip
```

and then reinstall using:
```shell script
sudo yum install php73-php-pecl-zip
```

and update `php.ini` file:
```sh
display_errors = 1
```

```sh
extension=/opt/remi/php73/root/usr/lib64/php/modules/zip.so
```


Run following command to solve permission issues:
```shell script
sudo chown -R apache:apache /var/www/html/release/
```

Restart the Apache:
```shell script
sudo systemctl restart httpd
```

Run composer install from SSH, make sure you remove `composer.lock` file:
```shell script
cd /var/www/html/release/
sudo composer install
```



#### To install `nodejs`

```shell script
curl –sL https://rpm.nodesource.com/setup_14.x | sudo bash
```

```shell script
sudo yum install –y nodejs
```

Check version:
```shell script
node -v
```

Run following command so that all users can run `npm` commands:
```shell script
sudo chown -R $(whoami) ~/.npm
```


Give permission to writer folders:
```shell script
chmod -R 0755 /var/www/html/release/
```

 

#### Install `gitlab-runner`
https://docs.gitlab.com/runner/install/linux-repository.html - Follow the instruction for centOs
```shell script
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh | sudo bash
```

Install giltab-runner
```shell script
sudo yum install gitlab-runner
```

Visit https://git3.webreinvent.com/clients/rxconnect-dev/-/settings/ci_cd and check `Runners` section for `URL` and `token`. 
To register gitlab-runner, run following command:
```shell script
sudo gitlab-runner register
```

During the setup, in `tag` add term like `aws-rxconnect-<environment>` and choose `shell`


#### Install `git-ftp`
Visit: https://github.com/git-ftp/git-ftp/blob/master/INSTALL.md#linuxunix-based-systems-using-make and 
follow the instruction.

#### Change home directory of FTP user
- Login to SSH on aws server
- Run `sudo usermod -d /var/www/html <ftp-username>`
- Rest is normal ci configuration.

#### <folder> is not writable
- Login to SSH
- Run `cd /var/www/html/`
- Run `chmod -R 775 <laravel-folder>`
- Run `cd <laravel-folder>`
- Run `chmod -R 775 storage`
- Run `chmod -R 775 vendor`


#### Install `composer` from `.gitlab-ci.yml` | Resolve error `Installer Corrupter`
During CI and composer installation if you get an error like `Installer Corrupter`, then verify following settings in `php.in`:
```
allow_url_fopen = On
detect_unicode = Off
```

This should fix the issue.

####Some Useful commands you can use in `.gitlab-ci.yml` -
`php artisan vendor:publish --force --provider="WebReinvent\VaahCms\VaahCmsServiceProvider" --tag=assets`<br>
`php artisan vendor:publish --force --provider="WebReinvent\VaahCms\VaahCmsServiceProvider" --tag=seeds`<br>
`php artisan db:seed --force --class=WebReinvent\\VaahCms\\Database\\Seeders\\VaahCmsTableSeeder --env=XXXXXXX`<br>


```
npm install node-sass -g
npm rebuild node-sass -g
```

This should fix the issue.


## How to delete Statement
Run the following URL:

`<public-url>/api/deleteStatement?no_of_month=XX&account=XXXX`

### Params

no_of_month - integer - Required

account - string - Not Required

### Permissions
Work only in `122.160.175.124` IP address.

You can change IP from Env.

Env variable name: `DEVELOPMENT_ADMIN_IP`

#### How to access the Database
###### Step 1
- Open AnyDesk and access the office Laptop using credential given:
Remote ID: 359607429
Password: anydesk@2020

###### Access the Production Database
- Run the xamm
- Open the http://localhost/sb/aws-phpMyAdmin/index.php
- Then login using the username and password shared in our PMS toll.
- The database Name is `rxconnect_production`

###### If you delete the database form the Production Server
- Run the MySQL Workbench 8.0 CE
- Then connect the server using the credential (Already confogured don' need to configure anything)
- Then you can add and delete database from there

###### Access the Epcore(Vanteage) Database
- Run the Microsoft SQL Server Management Studio 18
- Then connect the server using the credential (Already confogured don' need to configure anything)
- The database Name is `DevEpicor10test`

---
### Change Log
- Install `npm install auto-changelog -g`
- To generate `CHANGELOG.md`, run `auto-changelog --commit-limit false` in the root folder of the project 

Maintain following pre-fixes to your commit messages:
```md
Added:
Changed:
Deprecated:
Removed:
Fixed:
Security:
```
---

### Database backup
 -  The database will be backed up by Cron job hitting the following url
 ```bash
    <base-url>/cron/rx/database/dump
 ```
 - The backed up sql file will be in the following `storage` folder

## Support us

[WebReinvent](https://www.webreinvent.com) is a web agency based in Delhi, India. You'll find an overview of all our open source projects [on github](https://github.com/webreinvent).

## License

The MIT License (MIT). Please see [License File](LICENSE) for more information.
