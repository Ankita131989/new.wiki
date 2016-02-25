Sub Domain Module:
===========================================================
INSTALL
===========================================================
1.) Add and configure domain module.
2.) Enable domain settings,domain theme,domain configuration,domain access,domain navigation
3.) Host entry in hosts file.(/etc/hosts) and setup virtual host
https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-14-04-lts
4.) Create domain which you want to create eg.(blogs.prosemedia.com)
5.) Add below line in settings.php:
    include_once(DRUPAL_ROOT . '/sites/all/modules/contrib/domain/settings.inc');