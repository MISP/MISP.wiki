# General questions
1. Where can I get support?

    If you have feature requests or you found a bug you can open a ticket on [MISP's github repository](https://github.com/MISP/MISP/issues).

    If you want to discuss about something related to MISP, want help from the community, etc... You have 
the [MISP Users mailing list](https://groups.google.com/forum/#!forum/misp-users) and the [MISP developers mailing list](https://groups.google.com/forum/#!forum/misp-devel).

***
# Specific questions
1. Can I configure MISP encrypted notification emails to contain more information in the subject?

   The setting MISP.extended_alert_subject allows you to have an extended subject. One word of warning though. If you’re using encryption : the subject will not be encrypted. Be aware that you might leak some sensitive information this way. Below is an example how the two subject types look like. First with the option disabled, then with the option enabled.
    ```
    Event 7 - Low - TLP Amber
    Event 8 - OSINT - Dissecting  XXX... - Low - TLP Amber
    ```

   (Taken from http://www.vanimpe.eu/2015/05/31/getting-started-misp-malware-information-sharing-platform-threat-sharing-part-3/)
2. How can I restart the workers?

    If you are on Ubuntu / Debian based systems:
    ```
    su www-data -c ''bash /var/www/MISP/app/Console/worker/start.sh''
    ```

    If you are on RHEL / Fedora based systems:
    ```
    su -s /bin/bash apache -c 'bash /var/www/MISP/app/Console/worker/start.sh'
    ```
3. How can I redirect HTTP to HTTPs?

    ```
<VirtualHost *:80>
        ServerAdmin misp@misp.misp
        ServerName misp.misp.misp
        ServerAlias misp-int.misp.misp

        Redirect permanent / https://misp.misp.misp

        LogLevel warn
        ErrorLog /var/log/apache2/misp.local_error.log
        CustomLog /var/log/apache2/misp.local_access.log combined
        ServerSignature Off
</VirtualHost>

<VirtualHost *:443>
        ServerAdmin misp@misp.misp
        ServerName misp.misp.misp
        ServerAlias misp-int.misp.misp

        DocumentRoot /var/www/MISP/app/webroot
        <Directory /var/www/MISP/app/webroot>
                Options -Indexes
                AllowOverride all
                Order allow,deny
                allow from all
        </Directory>

        SSLEngine On
        SSLCertificateFile /etc/ssl/misp.misp.misp/misp.crt
        SSLCertificateKeyFile /etc/ssl/misp.misp.misp/misp.key
        SSLCertificateChainFile /etc/ssl/misp.misp.misp/mispCA.crt

        LogLevel warn
        ErrorLog /var/log/apache2/misp.local_error.log
        CustomLog /var/log/apache2/misp.local_access.log combined
        ServerSignature Off
</VirtualHost>
    ```
   (Taken from http://www.vanimpe.eu/2015/05/31/getting-started-misp-malware-information-sharing-platform-threat-sharing-part-3/)