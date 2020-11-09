I added the following lines to the .htaccess file

```pre
RewriteCond %{HTTPS} !=on
RewriteCond %{HTTP_HOST} !^www\.
RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

Which will result in any http: request being rerouted to https://

This should also fix item 311484192 (SSL Not used everywhere (amember, eg))