Domain redirect files are useful for link shortening, as well as fixing links that are in a new location.
```
  To add a domain redirect file, simply create a file called "redirects.ini" inside the root of your desired
  domain directory.
  To add a redirect for a specific path, simply add the following line (replacing the uppercase text):
    PATH > REDIRECT_URL
  To make all requests to the desired domain redirect, add the following line (replacing the uppercase text):
    * > REDIRECT_URL
  Example:
    /redirect/ > http://www.example.com/
```

[< Configuring your server](https://github.com/TermerMC/Twister/wiki/Configuring-your-server)   |   [Developing modules >](https://github.com/TermerMC/Twister/wiki/Developing-modules)