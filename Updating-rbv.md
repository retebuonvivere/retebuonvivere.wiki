How to update retebuonvivere
----------------------------
Edit path/to/reponame/drupal/makes/rbv_make/lastmakefilename.make and change modules version with latest panopoly version.

```shell
cd path/to/sitename
drush make path/to/reponame/drupal/makes/rbv_make/lastmakefilename.make .
```

* If you want to skip drupal core updates

`drush make --no-core path/to/reponame/drupal/makes/rbv_make/lastmakefilename.make .`