- [brat](http://brat.nlplab.org/)
- [installation](http://brat.nlplab.org/installation.html)
- apache conf
```
AddHandler cgi-script .cgi
Addtype image/x-icon .ico
AddType application/xhtml+xml .xhtml
AddType font/ttf .ttf
...
<Directory /path/to/brat-v1.3_Crunchy_Frog>
    Options Indexes MultiViews FollowSymLinks
    Order allow,deny
    Allow from all
    AllowOverride Options Indexes FileInfo Limit
    SetHandler default-handler
</Directory>
```