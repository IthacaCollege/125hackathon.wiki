# General

The 125th-anniversary site is [hosted on Pantheon](http://dev-125hackathon.pantheonsite.io/), and based on the [Acquia Lightning Distribution](https://www.acquia.com/products-services/acquia-lightning), and uses the [Four Kitchens Emulsify theme](https://www.drupal.org/project/emulsify). 

# Getting Started

1. You need access to the Pantheon site. Contact Eric.
2. Install [Kalabox](http://www.kalabox.io/)
2. Install tools:
  a. Node.js >= 4.5 (We recommend using [nvm](https://github.com/creationix/nvm) for managing Node JS versions on your machine)
  b. [composer](https://getcomposer.org/)
3. Install [Kalabox](https://kalabox.io/)
4. Download the site by activating it in the Kalabox environment, when prompted select the option that downloads the database and files.

# Drush Aliases

We have created a number of Drush Aliases that make it easier to complete common development tasks. When using the drush aliases you will need to use the @ic.local alias even when working locally in the Kalabox managed folder.

```kbox drush @ic.loc statusss``` - A quick way to test if all the aliases are working, will output the status of your local and the pantheon dev site.

```kbox drush @ic.loc data-dev``` - Pulls down the dev database locally and sanitizes it. *NOTE:* Pulls down database from stage and live if you replace -dev with -stage and -live respectively.

```kbox drush @ic.loc confex``` - Disables the development modules and exports configuration, and then enables the dev modules too.

```kbox drush @ic.loc confim``` - Imports configuration from files, and enables dev modules, clears caches.

```kbox drush @ic.loc rebuild``` - Runs composer install and logs in as uid1.

```kbox confim-no-dev``` - Imports configuration from files, updates database and clears caches.

```kbox drush @ic.loc files-dev``` - Pulls down the files from dev. *NOTE:* Pulling down files from stage and live if you replace -dev with -stage and -live respectively.

