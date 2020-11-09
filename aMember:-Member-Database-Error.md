It turns out that we needed to set up an external CRON (periodic) job that 'hits' or 'visits' the url https://naiwe.com/amember/cron at least once a day. I had already set up a cron job to gather error logs, so I added the url to the cron. I set it up to hit the site 2x a day. I reviewed the Amember Admin panel and verified we're set up for 'external cron.'


After the cron ran the first time I inspected the database (naiwe_amember) table (am_store) row (cron-last-run) and noticed it updated the value column showing a new value of '1568833426' (which is the UNIX time stamp for "Wednesday, September 18, 2019 3:03:46 PM GMT-04:00 DST". This is the time I ran the cron.

I ran the cron job again and the value did not change. Upon inspecting the cron.php code (amember/library/Am/App.php) I determined that the Amember software determines if it needs to run again (as determined in the function 'needsRun()') - and if we have already run (self::DAILY) today, it won't re-run the cron/admin software, and will not update the cron-last-run value. This is normal.

I expect that many admin functions (such as regular cleanup and daily emails) will now start to function regularly. While there is no down-side to running the cron twice daily, I will monitor to see if we need to reduce it to once daily. Otherwise, this should close this issue.

## Background
> April Michelle Davis: I didn't notice it yesterday, but the error is back: "Cron job has been running last time at 09/17/19, 02:22 AM, it is more than 24 hours ago. Most possible external cron job has been set incorrectly. It may cause very serious problems with the script. You can find info how to set up cron job for your installation here."

I've researched the error: 317390544

"Cron job has been running last time..."

And the other error: "key file..."

I added the file "key.php" to ./application/configs/key.php

``<?php return 'tRzm7wsQrHToWWkjznIJ2eGzfkGjCRiWnNWXpj4EsIegYd2iWW6Rg0IgwELpfun4aSJw1FCGYcLpRy';?>``

Which has quieted the second error.



I'm seeing this error in the table "naiwe_amember.am_error_log."

Exception Zend_Mail_Protocol_Exception

Zend_Mail_Protocol_Abstract->_connect [ library/Zend/Mail/Protocol/Smtp.php : 167 ]

Zend_Mail_Protocol_Smtp->connect [ library/Zend/Mail/Transport/Smtp.php : 210 ]

This may mean that the error is related to the Email error not being sent (317391689). I'm moving on to that problem to see if it will fix this one

---

I researched this under the Emails error (317391689) and found the config data for amember. It shows that "smtp.gmail.com" is the email server. The TXT/spf record I added to the DNS records should fix the email problem, which will fix the cron problem, which in turn will fix this problem.
