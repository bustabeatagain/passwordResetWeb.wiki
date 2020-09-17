[General](#general)  
[Enable IIS Windows features](#enable-iis-windows-features)  
[Configure IIS to map extensions correctly to modules](#configure-iis-to-map-extensions-correctly-to-modules)  
[Create the simplest possible web application](#create-the-simplest-possible-web-application)  

## General
This document describes how to configure IIS 10 on Windows 10 to use WIA - Windows Integrated Authentication
Simply put, IWA enables you to authenticate to a web application without having to specify your username and password.

## Enable IIS Windows features
Run optionalfeatures.exe

Check "ASP\.NET 4.8"  
![](images/wf-1.png)  

Check "Internet Information Services"  
![](images/wf-2.png)  

Expand "Internet Information Service", "World Wide Web Services", and then "Application Development Features".  
Check the following features:  
* .NET Extensibility 4.8
* ASP\.NET 4.8
* ISAPI Extensions
* ISAPI Filters  

![](images/wf-3.png)  

## Configure IIS to map extensions correctly to modules
Open a command shell.  
Change directory:  
```
cd %SYSTEMROOT%\Microsoft.NET\Framework64\v4.0.30319
```
Run command:
```
aspnet_regiis.exe /i
```

## Create the simplest possible web application
Start IIS Manager by running command  
```
inetmgr.exe  
```
It should be in your path, but in case it isn't, you can find it in this location:  
```
%SystemRoot%\System32\Inetsrv
```
Right-click on the "Default Web Site" and chose "Add Application..."  
![](images/iis-1.png)  

