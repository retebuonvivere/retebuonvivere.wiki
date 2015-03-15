How to update retebuonvivere
----------------------------
I'm writing here instructions mainly as a reminder, so they can change a bit, depending on one's own enviroment.

* get into www-data as primary group (avoid drush cache permission problems this way)

  `newgrp www-data`

* create new make file

  Edit `path/to/reponame/drupal/makes/rbv_make/lastmakefilename.make` and change modules version with latest panopoly version. Change also drupal core version and add modules with versions in case you need to update modules out of the panopoly pachage.

* update files
  ```shell
  cd path/to/sitename
  drush make path/to/reponame/drupal/makes/rbv_make/lastmakefilename.make .
  ```

  * If you want to skip drupal core updates

    `drush make --no-core path/to/reponame/drupal/makes/rbv_make/lastmakefilename.make .`

  * On my system I also need to use the --concurrency option
    `drush make --concurrency=5 path/to/reponame/drupal/makes/rbv_make/lastmakefilename.make .`

* Update database (if needed)

  `drush updb`

* check results in report/status page of your website

* there is a bug with profile and you'll probably need to update database manually. Go to phpmyadmin and

  ```SQL
  UPDATE `system` SET status=1 WHERE name='rbv_profile';
  ```