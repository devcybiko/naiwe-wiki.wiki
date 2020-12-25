## Template Sidebar Widgets

You can change all the members' blog sidebar widgets by modifying the `Member Template` site. Just update the Widgets on that site and when the site-wide CRON job runs (**2pm EST daily**) everyone's Sidebar Widgets will also update.

## Implementation Details

I had to create scripts to update every member's sidebar. The scripts are in the `~/bin` folder on the GoDaddy site and are called:

* `widget_update.sh`
* `foreach_blog_id.sh`

I also update the `~/cron.sh` to run the `widget_update.sh` for each blog_id __daily at 2 pm EST.__

This will force all users' sidebar widgets to look the same.

If  user changes their widgets, they will be reset within 24 hrs.

NOTE: Certain blogs/sites should NOT be updated. These include the NAIWE main site, Blogs (news), Members Library (articles), and of course the "membertemplate" blog. These are excluded in the call to the `foreach_blog_id.sh` as a list of excluded `blog_id`s. __NOTE: `blog_id`s are NOT the same as `user_id`s!__