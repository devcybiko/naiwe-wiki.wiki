Other issues that are not performance issues include:

1) Dozens of unused plugins

2) Old versions of Wordpress, Buddypress, aMember, and other plugins

3) "Old" files on the fileserver and old tables in the database for members who have left the site

The biggest problem is performance. A single click on NAIWE takes over 10 seconds to resolve. Google SEO takes a very dim view of this and I"m sure it's affecting our SEO.

Solutions:

* Replace MySql with a local database or Replace MySQL with a file-based database

- - This will reduce database accesses across the network. If the database is local our render times will go down

* Rehost on a better server than GoDaddy (or a dedicated server)

- - GoDaddy has given us a "shared" server. It is woefully inadequate to the task of managing a website for300+ members and it is shameful that GoDaddy agreed to host NAIWE on this server

- - Since we are on a shared server, we get only a slice of the total CPU time

- - Also, we cannot reboot the server since 7 other sites are on the same server

- - I have noticed that when GoGaddy does maintenance and *does* reboot the server we get an immediate performance boost

- - I think AWS Lightsail or EC2 servers will be better. But they're pricier.

- - Lightsail starts at $3.50/mo but the servers aren't necessarily powerful enough. The good news is we can keep incrementing the memory/cpu until we find a good configuration.

- - AWS MySQL is quite expensive so we'll want to implement our own solution

- - I have hosted NAIWE (prototype) on my desktop using local servers and databases and noticed an immediate improvement

- - I have also hosted NAIWE (prototyp) on EC2 and AWS-MySQL with a considerable performance improvement

- - The big unknown is the cost. It could be as much as $40/mo depending on configuration and how many users hit the site.

* Install plugins that create static pages out of the Wordpress site. This means that most of the pages which never change (like the home page) will be saved as HTML on the server. When a user visits the site the saved (cached) page is delivered rather than recomputing the page with WordPress.