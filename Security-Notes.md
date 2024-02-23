## php-gettext

1. In Cacti:
   * Reported issues: https://github.com/Cacti/cacti/issues/2508
   * File Location: https://github.com/Cacti/cacti/tree/develop/include/vendor/phpgettext
   * Patched on 1.0.12（Until Cacti v1.2.26):
     * https://bugs.launchpad.net/php-gettext/+bug/1522900 / http://bugs.debian.org/830699
     * https://github.com/Cacti/cacti/issues/3163
2. Old Repo(1.0.8 until Nov 2009):
   * Web: https://savannah.nongnu.org/projects/php-gettext/
   * cvs -z3 -d:pserver:anonymous@cvs.savannah.nongnu.org:/web/php-gettext co php-gettext
3. Original Repo(1.0.12 until Nov, 2015):
   * Web: https://launchpad.net/php-gettext
   * bzr branch lp:php-gettext
4. Modified Repo(1.0.12-6 until Feb, 2024), included two CVE fixing: CVE-2015-8980, CVE-2016-6175
   * Web: https://launchpad.net/ubuntu/+source/php-gettext
   * git clone https://git.launchpad.net/ubuntu/+source/php-gettext
   * Download/Install-able from Ubuntu pool universe channel
5. Another topic for CVE-2016-6175:
   * Bug Report: https://bugs.launchpad.net/php-gettext/+bug/1606184
   * Fixing: https://github.com/NagVis/nagvis/commit/4fe8672a5aec3467da72b5852ca6d283c15adb53

## phpmailer

1. In Cacti:
   * v6.1.8 (Until Cacti v1.2.26), a obsoleted file phpmailer.lang-am.php since v6.1.6
2. The latest release: v6.9.1, including:
   * Security Fixing: CVE-2020-36326, CVE-2018-19296(6.1.8+), CVE-2021-3603, CVE-2021-34551
   * Various fixing for PHP 8.x compatibility (Until v6.9.0)

## phpseclib

1. v2.0.46 in Cacti until Feb 22 2024 

## (PHP)GetText/Language

1. In Cacti
   * Reported issues: https://github.com/Cacti/cacti/issues/4521: Related to PHP 8.1, finally revert 5.6.1
   * File Location: 
     * https://github.com/Cacti/cacti/tree/develop/include/vendor/gettext
     * https://github.com/Cacti/cacti/tree/develop/include/vendor/cldr-to-gettext-plural-rules
   * gettext: patched on v4.6.3 (Until Cacti 1.2.26):
     * https://github.com/Cacti/cacti/issues/3341
   * cldr-to-gettext-plural-rules: add 9747cd78 commit on top of v2.5.0
2. Current Official Repo:
   * cacti->gettext: 
     * git clone https://github.com/php-gettext/Gettext.git
   * cacti->cldr-to-gettext-plural-rules: 
     * git clone https://github.com/php-gettext/Languages.git
   * The latest gettext 4.8.11, cldr-to-gettext-plural-rules is 2.10.0, including
     * Various fixing for PHP 8.x compatibility 

## phpsnmp

