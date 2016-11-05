## Welcome to the Wikileaks search app.

This is a modded version of the original project to focus on bulk searching the emails.

[Source Code](https://github.com/defiancedev/Wikileaks)

### Setting Up

Get a valid email cache! It will make the app MUCH faster and will save wikileaks on bandwidth.

[Here is a starter pack for now. Wikileak cache](https://mega.nz/#!5YwzXLKK!-9FFws27Ywpwm8rfWBjO0TJZwz2Fcz7HZnfE0T_Qd-g)

Add the cache to the cache folder. The cache folder can be located via the App Settings tab. By default it should be located where the app was installed and within the directory App_Data\Cache.

### Using

Click "App Settings" tab and make sure those are to you're liking.

Click the "Filters" tab and create, update, or delete the filters.

a. Search terms are comma separated values so feel free to enter what you feel is important. It will loop through each value and match it in the document(s).

b. The color must be a valid html color, the basics should work (red, black, yellow), I haven't test other colors.

Set the wikileak start and end ID's you want to search through.

Click Search!

### Technicals

This is a wpf app written in c#. You can download a free edition of Visual Studio [here](https://www.visualstudio.com/vs/community/) 

The email search is set up to run against the podesta emails. The default url is in App Settings. 
Basically it downloads the .eml file to the cache and does a search against full contents of the email, including attachments. NOTE: It won't find anything inside .zip attachments since a zip file 'encodes' the content.

The cache and result file names match the emailid.

Attachments are not implemented yet.

*It's vaporware. *

This is NOT an enterprise level app. It's just a brain dump of code to get through these emails.
