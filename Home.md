## SPO.Audit Overview

Have you ever wanted to know how fast your site collections are growing and track it over time?

Would you like to track permissions changes over time for site collection admins, sub-sites and lists?

How many lists do you have over the list item view threshold? Has the threshold been changed on some lists?

How many sites do you have that haven’t been used in 6 months?

**You can answer these questions and many more with SPO.Audit!**

**SPO.Audit is a Windows application that collects data on SharePoint site collections from a remote client. The application uses the SharePoint CSOM and web services to collect the data. The data can be stored in an Access or SQL database.**

_**This release is an Alpha. There will be bugs. Please post any questions or bugs in the Discussions section above. Thank you!**_

SPO.Audit works with:
* SharePoint Online (as of 4/2016) 
* SharePoint 2013 On-Premises 
* SharePoint 2010 On-Premises (some data not available) 
* SharePoint 2016 – In testing

The data collected includes:
* Site collection settings 
* Sub-site settings and stats 
* List settings and stats 
* 2013 Workflows – Definitions, subscriptions and instances 
* 2010 Workflows – Templates and associations 
* And many more + additional data to be added

Future enhancements:
* Reporting 
* OneDrive for Business data 
* Managed Metadata 
* Looking for suggestions

This utility currently requires:
Access 2010 runtime if saving data to an Access database
[Download Access 2010 Runtime](https://www.microsoft.com/en-us/download/details.aspx?id=13255)

Databases supported:
* Microsoft Access 2010 or higher
* Microsoft SQL Server 2008 R2 or higher

Notes:
- The current version does not support a command-line implementation

[[images/SPO.AuditMainWindow.png]]
