- [brat](http://brat.nlplab.org/)
- [git](https://github.com/nlplab/brat)
- apache conf
```
<Directory /path/to/brat-v1.3_Crunchy_Frog>
    Options Indexes MultiViews FollowSymLinks
    AllowOverride Options Indexes FileInfo Limit
    AddType application/xhtml+xml .xhtml
    AddType font/ttf .ttf
    Addtype image/x-icon .ico
    Addtype text/css .css
    AddHandler cgi-script .cgi
    AddHandler php-script .xhtml
    AddHandler php-script .ico
    AddHandler php-script .png
    AddHandler php-script .ttf
    AddHandler php-script .gif
    AddHandler php-script .css
    Order allow,deny
    Allow from all
</Directory>
```
- there is an error related `relation annotation`
  - [#1221](https://github.com/nlplab/brat/issues/1221)
- conllu to brat format
  - [conllu.py](https://github.com/spyysalo/conllu.py)