[General](#general)  
[Enable IIS Windows features](#enable-iis-windows-features)  
[Configure IIS to map extensions correctly to modules](#configure-iis-to-map-extensions-correctly-to-modules)  
[Create the simplest possible web application](#create-the-simplest-possible-web-application)  

## General
This document describes how to configure IIS 10 on Windows 10 to use WIA - Windows Integrated Authentication  
Simply put, WIA enables you to authenticate to a web application without having to specify your username and password.

## Add web site to local intranet
Run inetcpl.cpl and select the "Security" tab:  
![](images/inetcpl-1.png)  

Click on the "Sites" button.    
![](images/inetcpl-2.png)  
 Make sure that none of the check-boxes are checked. That is the safest setting. Click "Advanced":  
![](images/inetcpl-3.png)  
Add the web site name. If you are just trying this out or during the development and test phase, you should only have "localhost" in the list of web sites.  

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

Fill in the following fields:
* Alias: wia  
* Application pool: .NET v4.5 Classic  
* Physical path: The path to an existing folder  

![](images/iis-2.png)  

Add the `index.aspx` file with the following content in the physical path. The content should be:  
```
<%=Context.User.Identity.Name%>
```

Enable Windows Authentication:
![](images/iis-3.png)  
![](images/iis-4.png)  

This is really all you need to enable the Windows Authentication.

Here is what the page looks like in Chrome:  
![](images/iis-5.png)  

## Limit access - authorization
Create a new group  
![](images/group-1.png)  
![](images/group-2.png)  

Add the following `web.config` file in the physical path:  
```xml
<configuration>
  <system.web>
    <authentication mode="Windows" />
    <identity impersonate="true" />
    <authorization> 
	    <allow roles="WIA" />   
	    <deny users="*" /> 
      <roleManager defaultProvider="AspNetWindowsTokenRoleProvider" enabled="true" />
    </authorization>
  </system.web>
</configuration>
```
This indicates that only the members of the WIA group that you just created are allowed access.  
If you added your current user, you should be able to access.  
Remove your user from the group, and you will be rejected.  

Use command
```
gpresult /v
```
to see current user's active group memberships.  
Remember that you have to log out and in before changes to group memberships take effect.  

## Granular control
If you just want to limit who can access the web application as a whole, you are done. But what if you want to control the content of the pages, or show information specific to the user, you need more control.  
First we need to allow all users access to the application. We do this by commenting out the `allow` and `deny` elements. The web.config file should look like this:  
```xml
<configuration>
  <system.web>
    <authentication mode="Windows" />
    <identity impersonate="true" />
    <authorization> 
<!--  
        <allow roles="WIA" />   
        <deny users="*" /> 
-->
      <roleManager defaultProvider="AspNetWindowsTokenRoleProvider" enabled="true" />
    </authorization>
  </system.web>
</configuration>
```
Then, let's add a bit of code to the `index.aspx` file. The file should look like this:  
```xml
<%@ Page Language="C#" %>
<%@ Import Namespace="System.Web.Security" %>
<html>
    <body>
        <p>
            <%=Context.User.Identity.Name%>
        </p>
        <%if(Roles.IsUserInRole("WIA")) {%>
            <p>
                WIA-user            
            </p>        
        <%}%>
    </body>
</html>
```
As you can see, the `Roles` class in the namespace `System.Web.Security` has a static method `IsUserInRole`. It returns `true` if the user is part of the specified group.  
Here is how the page looks like now in Chrome:  
![](images/asp-1.png)  

## What about ASP.NET Core?  
Let's first create a minimal Core application to test this out.  
Use the dotnet cli and give command:  
```
dotnet new webapi
```
Publish the web app
```
dotnet publish
```
You will also need to download and install [ASP.NET Core 3.1 Runtime](https://dotnet.microsoft.com/download/dotnet-core/thank-you/runtime-aspnetcore-3.1.8-windows-hosting-bundle-installer)  

Add a new application to IIS setting the physical path to the publish directory.  Follow instructions here: [https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/?view=aspnetcore-3.1](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/iis/?view=aspnetcore-3.1)

## Add connection to SQL Server Express
Connection string: Server=localhost\SQLEXPRESS;Database=master;Trusted_Connection=True;