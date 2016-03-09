How to update retebuonvivere
----------------------------
I'm writing here instructions mainly as a reminder, so they can change a bit, depending on one's own enviroment. Read more at https://www.drupal.org/node/2272177

* get into *www-data* as primary group (to avoid drush cache permission problems)

  `newgrp www-data`

* create new make file

  Edit `path/to/reponame/drupal/makes/rbv_make/lastmakefilename.make` and *update modules' versions* with latest panopoly and drupal core versions. Add latest contrib modules in case you need to update any module not included in the panopoly pachage.

* **(a) update files**
  ```shell
  cd path/to/drupalroot
  drush make --concurrency=5 path/to/reponame/drupal/makes/rbv_make/lastmakefilename.make .
  ```

  * If you want to skip drupal core updates

    `drush make --no-core lastmakefilename.make .`

  * On my system I also need to use the *--concurrency* option with value of 4 or 5
    `drush make --concurrency=5 lastmakefilename.make .`

  * If you need to exclude drush download cache

    `drush make --no-cache lastmakefilename.make .`

* **(b) Update database**

  `drush updb`

* check results in report/status page of the website at `websiteurl/admin/reports/status`
  * You might need to protect from writing default settings.php with 
    `chmod a-w sites/default/settings.php`

* there is a bug with profile and you'll probably need to update database manually. Go to *phpmyadmin* and

  ```SQL
  UPDATE `system` SET status=1 WHERE name='rbv_profile';
  ```
* If needed, this is a quick workaround to the layouts problem

  ```shell
  cd sites/all/modules/contrib/radix_layouts/plugins/layouts
  grep -rl container-fluid | xargs sed -i 's/container-fluid/container/g'
  ``` 

* Check out RBV features at `websiteurl/admin/structure/features`, you might need to update or revert something.

* **(c)** Commit changed makefile (and any other needed change) in git repository
  ```shell
  git add -A
  git commit -am "message"
  git push
  ```

* Update the server using *webmin*

* login in the server with *ssh*, and pull the changes
  ```shell
  ssh user@servername
  cd retebuonvivere
  git pull
  ```

* verify features' status if you committed any changes
  ```shell
  cd drupalroot/sites/all/features
  drush fd
  ```

* re-run part **(a)** and **(b)**

* clear site caches if needed
  `drush cc all` or `drush cc css-js` or `drush cc views` or ...

* check status report in the production website

update theme
------------
* After updating kalatheme (<code>drush up kalatheme</code>) remember to go to the settings page (/admin/appearance/settings/rbv_kala_default) and resave it.