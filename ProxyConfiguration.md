![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Proxy Configuration
The proxy configuration allows setting a customized proxy address which will be used by the EFSA catalogues browser to open internet connections. Note that by default the tool tries to configure the proxy address automatically, 
therefore the proxy configuration may be not required to launch properly the application.
If the application is not able to detect your proxy, you will receive a connection error, even if your machine is correctly connected to internet. In this case the proxy configuration is needed.

Once the proxy is configured, the application can be launched (see [Installation](Installation), Launching the application Section).

## Manual Configuration
The proxy host name and port can be set in the _**EFSA-catalogues-browser-installer-win-64\config\proxyConfig.xml**_ file, which is contained in the directory where the application was installed (_**EFSA-TSE-data-submission-tool-installer-win-32\config\proxyConfig.xml**_ for 32-bit versions).
This file contains the 3 entries in .xml format. In particular:
* set the _**Proxy.Mode**_ property to MANUAL
* put inside the _**Proxy.HostName**_ property the host name or the IP address of your proxy
* put inside the _**Proxy.Port**_ property the port which is listened by your proxy (in most of the cases this is 8080)

The final configuration should appear as the following:
    \<entry key="Proxy.Mode"\>_**MANUAL**_\</entry\>
    \<entry key="Proxy.HostName"\>_**your.proxy.hostname**_\</entry\>
    \<entry key="Proxy.Port"\>_**yourport**_\</entry\>

## Automatic Configuration
It is also possible to set the _**Proxy.Mode**_ property to AUTO. In this case other settings will be ignored and the tool will try to identify proxy settings automatically.

## No proxy 
If the _**Proxy.Mode**_ property is set to NO_PROXY then the tool will not use any proxy. This is the default setting, but if you reached this page of the help is probably because of some connection issues!!


