- [brat](http://brat.nlplab.org/)
- [installation](http://brat.nlplab.org/installation.html)
- apache conf
```
<Directory /hanmail/develop/brat-v1.3_Crunchy_Frog>
    Options Indexes MultiViews FollowSymLinks
    AllowOverride Options Indexes FileInfo Limit
    AddType application/xhtml+xml .xhtml
    AddType font/ttf .ttf
    AddHandler cgi-script .cgi
    AddHandler php-script .xhtml
    Order allow,deny
    Allow from all
</Directory>
```