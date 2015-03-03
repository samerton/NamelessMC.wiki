**To install NamelessMC, make sure you have these things:**

* A web server running PHP 5.5+ 
* A MySQL database 
* Basic knowledge of editing a PHP file 

If you wish to use NamelessMC to it's full extent, you can also install these optional things:

* [BungeeAdminTools](http://www.spigotmc.org/resources/bungee-admin-tools.444/) - (for infractions)
* [BuyCraft](https://www.buycraft.net/) - (for donations)
* [MCMMO](http://dev.bukkit.org/bukkit-plugins/mcmmo/) - (for stats)

# Installation Guide:

1. Download NamelessMC from [here](https://github.com/samerton/NamelessMC/wiki/Overview#downloads--support) and upload it to your web server
2. Open `inc/init.php`
3. Under "mysql" put in your database details (line 19):

`'mysql' => array(`

`'host' => '', // Web server database IP (Likely to be 127.0.0.1)`

`'username' => '', // Web server database username`

`'password' => '', // Web server database password`

`'db' => '' // Web server database name`

),`

5. Under "cookie_name" (line 37), put in the name you wish to have for the cookies in the database. (example: 'cookies'):

`'cookie_name' => '', // Name for website cookies`

6. If you wish to add BungeeAdminTools integration, add your MySQL database information used for the BungeeAdminTools database under "mysql_bungee" (line 30):

`'mysql_bungee' => array(`
`'host' => '', // Bungee database IP`
`'username' => '', // Bungee database username`
`'password' => '', // Bungee database password`
`'db' => '' // Bungee database name`
),`

7. Save & close `inc/init.php`
8. Visit the address of your web server in your browser.
9. Complete the easy to use setup.
10. Delete install.php
11. Done! Enjoy using NamelessMC.

# Common Problems:

### Error 1
**Error:**
`Fatal error: Can't use function return value in write context in install.php on line 266`

**Meaning:**

Your PHP version is not 5.5+

**Fix:**

Update your PHP version to 5.5+

### Error 2
**Error:**
`No connection could be made because the target machine actively refused it.`

**Meaning:**

Your mySql information is wrong, the mysql database is on a different server and the ip is blocked by mysql. then there are also the possibility that the firewall is blocking it. Finally it's lisening on a different IP.

**Fix:**

Look at your mySql Information and fix the information if there is an information error. Else try to query this in

`GRANT ALL ON *.* to user@'%' IDENTIFIED BY 'password';`

`GRANT ALL ON *.* to user@localhost IDENTIFIED BY 'password';`

Where you can change the user@ip and password

Else change

`Localhost`

To

`127.0.0.1`
