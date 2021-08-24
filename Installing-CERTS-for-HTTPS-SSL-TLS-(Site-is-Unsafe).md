Steps:

1. Generate private key:
`openssl genrsa -out example.key 2048`

2. Generate CSR (Certificate Signing Request, you'll need 2 - one for naiwe.com, one for *.naiwe.com)
`openssl req -new -sha256 -key example.key -out example.csr`

3. Answer the questions:
```
$ openssl req -new -sha256 -key example.key -out example.csr
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:US
State or Province Name (full name) [Some-State]:Virginia
Locality Name (eg, city) []:Richmond
Organization Name (eg, company) [Internet Widgits Pty Ltd]:NAIWE
Organizational Unit Name (eg, section) []:.
Common Name (e.g. server FQDN or YOUR name) []:naiwe.com (*.naiwe.com for wildcard)
Email Address []:greg@agilefrontiers.com

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
```
4. Submit the resulting .csr file to the signing authority (ssl2buy for *.naiwe.com,
sectigo.com for naiwe.com)

5. There are multiple ways the verify the site to the authority. I found the easiest is to use the ".well-known" PKI file.

* on naiwe.com's home directory, create the '.well-known' folder
* inside that folder, create 'pki-validation' folder
* inside that folder, create the text file from the authority (they'll provide both a cryptic filename and cryptic text to put in it)
* EX: 2F87C217FC706C85C28E433CE013B8A8.txt

`5AB0EC30A49B3E6A9C8FBD2AB2D6040CEA9C6996E2E28841900102F0C6B3A5D6
sectigo.com`

6. Go back to the Authority website and download the certificate (.crt) [they may email it to you] - this could take a few minutes since their servers have to read the PKI file you just installed
7. Go to GoDaddy.com and go the the CPanel. Select Security -> SSL/TLS
8. Find the area where the certs are shown:
9. Click on the "Update Certificate" link for the correct domain
![Godaddy - CPanel](https://github.com/devcybiko/naiwe-wiki/blob/main/Screen%20Shot%202021-08-24%20at%202.13.39%20AM.png)
10. Drop the CRT code in the textarea and the Private Key (step 1, above) and submit (don't worry about the "combo" cert)
11. For 'naiwe.com' also click on "Autofill by Domain" - you'll need to do this to make sure all the additional subdomains are authenticated

```
autodiscover.naiwe.com
 cpanel.naiwe.com
 cpcalendars.naiwe.com
 cpcontacts.naiwe.com
 mail.naiwe.com
 naiwe.com
 webdisk.naiwe.com
 webmail.naiwe.com
 www.naiwe.com
```
12. Test it.
- https://naiwe.com
- https://user_666.naiwe.com/

