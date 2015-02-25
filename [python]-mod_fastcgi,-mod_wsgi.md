- [HOWTO Use Python in the web](https://docs.python.org/2/howto/webservers.html)
- mod_fastcgi
  - [Apache, FastCGI and Python](http://www.electricmonk.nl/docs/apache_fastcgi_python/apache_fastcgi_python.html)
    - [WebOP, middleware](http://docs.webob.org/en/latest/reference.html)
    - mod_fastcgi가 하는 일은 위 URL에서 나오는 아래 그림을 보면 이해할 수 있다
![그림1](http://www.electricmonk.nl/docs/apache_fastcgi_python/flow_fastcgi.png)
    - 'Listen on socket','Read request from socket','Response'는 전부 User script의 영역이다.
    - 즉, `import fcgi`를 이용해 처리. 이때 여러가지 편의기능을 제공하는 WebOP과 같은 middelware를 사용할 수 있다. 물론 `import cgi`를 사용해서 직접 작성하는 것도 가능하다. 

- mod_wsgi
  - [Why are you using embedded mode of mod_wsgi?](http://blog.dscpl.com.au/2012/10/why-are-you-using-embedded-mode-of.html)
  - [Quick Configuration Guide](https://code.google.com/p/modwsgi/wiki/QuickConfigurationGuide)
  - [Python C Extensions And mod_wsgi](http://emptysqua.re/blog/python-c-extensions-and-mod-wsgi/)