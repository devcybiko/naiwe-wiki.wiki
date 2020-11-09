I was able to isolate the problem.



The file: wp-content/themes/bp-naiwe-frontend/header.php was apparently modified to add a cross-over between the main website and the admin website as part of the "buddy press" plugin. The following line:



 29: $mem_pass = $amdb->get_col("select pass from amember_members where login = '$cur_wp_user->user_login'");

should have been:



 29: $mem_pass = $amdb->get_col("select pass from am_user where login = '$cur_wp_user->user_login'");



Sometime around 2016 there was a transition from one version of amember to a newer one. (This is evidenced by two sets of tables in the 'amember' database. The older tables have datestamps that stop sometime in 2016). The database was updated from old tables (amember_xxx) with new tables (am_xxx) but the modified file (above) was never updated.



There is also a reference to a global database field ($db) that had no value. This is what caused the 500 error. I commented out that line of code and the site appears to work fine without it.



I've done a cursory testing of the site using April's credentials and both the Admin and User sites work simultaneously in the same browser.



I will check on the site in a few days to verify this is the appropriate fix.

