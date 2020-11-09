I found the problem - but I don't understand why it happens.

Apparently, when you create a "post_tag" that is the same name as a "category" the database creates a duplicate name. This causes a problem when you go to edit the categories as it doesn't know which to update - the post_tag or the category.

I've isolated the problem tags/categories and by hand fixed the error. But this is an error in WordPress itself. It could recur. But for now, you should be able to edit all the tags/categories without problems.

## Background

> April Michelle Davis
I went in and deleted one category with no posts, but it won't allow me to delete the other category with no posts.

> Greg Smith
Let me know the category and I'll delete it from the database. Unfortunately this may take either custom code by me - or you'll have to ask me everytime it fails. This is a bug in Wordpress. :(

> April Michelle Davis
Please delete the "networking" category, which has no items in it. Thanks!