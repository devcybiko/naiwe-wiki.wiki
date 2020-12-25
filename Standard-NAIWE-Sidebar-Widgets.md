I had to create scripts to update every member's sidebar. The scripts are in the `~/bin` folder on the GoDaddy site and are called:

* `widget_update.sh`
* `foreach_blog_id.sh`

I also update the `~/cron.sh` to run the `widget_update.sh` for each blog_id daily at 2 pm EST.

This will force all users' sidebar widgets to look the same.

If  user changes their widgets, they will be reset within 24 hrs.

NOTE: Certain blogs/sites should NOT be updated. These include the NAIWE main site, Blogs, and Articles. These are excluded in the call to the `foreach_blog_id.sh` as a list of excluded `blog_id`s. __NOTE: `blog_id`s are NOT the same as `user_id`s!__