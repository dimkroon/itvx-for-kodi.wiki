> [!IMPORTANT]  
> Logging in with username and password is working again in viwX 1.6.2.
The procedure described below is no longer necessary to sign in to your ITVX account, 
but exporting and importing tokens remains available in viwX in case logging in
breaks again some day.


Alternative authentication methods
==================================

Before you can watch any programme with viwX you need to sign in
with your itv account. Traditionally viwX only supported signing in with your 
username (email) and password on viwX's settings page. However, the past few 
months have seen an increasing number of failed sign in attempts, 
up to the point that signing in became quite impossible.

Although I'll try my best to keep signing in by username and password in a 
workable state, we must anticipate continuing problems with signing in.
As a workaround, viwX 1.6.0 now offers an additional way to provide 
credentials by importing authentication tokens from a web browser or another 
Kodi device where you are already signed in.

The general idea is to save existing tokens to file and import this file into 
viwX. For a lot of users this will probably mean that you'll have to save the 
tokens on one device and import it on another. It doesn't really matter how 
you transfer the file with the saved tokens - you could store it on a flash 
drive if both devices have a USB port, but if you want to save to a network 
share you might need to make that share available as a file source in Kodi. 
There is a [how-to](https://dimkroon.net/en/guides/howto-add-file-source.html) 
regarding file sources in Kodi on my website. Keep in mind though, that 
this primarily addresses adding a web page with Kodi add-ons as file source, but 
the principle of adding a (Windows) network share is basically the same.

If you have another Kodi device with viwX where you are already signed in, 
it's best and easiest to export these authentication tokens. 
Another, slightly more involving method, is to obtain the tokens from cookie 
data stored in your web browser.


## Export tokens from viwX
If you know your way around Kodi's file structure and both device are easy 
accessible over the network, you can simply copy the file `itv_session` in 
viwX's user data from one device to another. Restart Kodi and you're good to go.

To make life a bit easier there's now an option in viwX's settings to export 
authentication data to file in a folder of your choosing. Open viwX's settings 
in section 'itvX account' and select the option 'export authentication tokens'. 
When epxort finishes successfully a message box will show up with the full path 
of the file. This file can then be imported in viwX on antoher device.


## Extract tokens from a web browser.
This method requires a little more hands-on work, but if you just follow 
each step we'll get you through.

Open a web browser on a computer, visit itvx.com and sign in. 
Ensure you're signed in by playing a video. As soon as something plays, 
albeit an advert, you know you're signed in and you can stop playing.

Open a simple text editor with a new empty file. This is where 
we'll paste the cookie data in. Use a simple text editor, not a word 
processor like MS Word. On windows, notepad will do nicely.

Now, go back to the web browser and while you remain on itv's website, 
open de web browser's developer tools by pressing F12. If nothing happens, 
try pressing Ctrl+Shift+I. Depending on your browser's settings the 
developer tools may open from the side, the bottom, or even in a separate 
window. It doesn't matter at all for our purpose, just make it yourself 
easy and click on the border and drag it as large as you can get.

We now have to locate the cookie data, but that differs a bit depending on 
the type of web browser you use. Below you'll find the procedure for both 
Firefox-like browsers and Chromium derivatives. Initially your window will 
most likely look very different to the screenshots shown below, but just 
follow the procedure step by step. 

If you don't know what kind of browser you have, just try step one of both 
versions, and you'll probably find that only one matches your browser.


### Copy cookies from Chromium

Below is a screenshot of a Chromium clone (Vivaldi), but most other 
Chrome-like browser will be no different. 


![chromium-cookie](https://github.com/user-attachments/assets/0f496c98-a0dd-4307-a966-005223743a71)


1. Click on 'Application' in the top menu.
2. Open 'Cookies' by clicking on the arrow next to it, and click on 
   'https://www.itv.com'
3. Locate the cookie 'itv.Session' in the list and click on the name.
4. Select the cookie value by double-clicking somewhere in the text field, 
   or by dragging your mouse from the first character to the last.
   Press Ctrl+C to copy the data, or right-click and use 'copy' from the 
   context menu.

Go to the text editor you opened earlier and paste the data into the editor. 
Save the file with any name you like, but use extension '.txt'; e.g. 
'itv-cookie.txt'.


### Copy cookies from Firefox

Below is a screenshot of Firefox, but most other Firefox-like browsers 
will look very much the same. 


![firefox-cookie](https://github.com/user-attachments/assets/fc9dbb20-62fd-4cd7-bbba-8c34adbb8bc6)


1. Click on 'Storage' in the top menu.
2. Open 'Cookies' by clicking on the arrow next to it, and click on 
   'https://www.itv.com'
3. Locate the cookie 'itv.Session' in the list and click on the name.
4. Select the top row, right-click and select 'copy' from the context menu.

Go to the text editor you opened earlier and paste the data into the editor. 
Save the file with any name you like, but use extension '.txt'; e.g. 
'itv-cookie.txt'.


## Import tokens into viwX
Open viwX's settings, enter section 'itvX account' and select 'Import 
authentication tokens'. In the file browser that now appears, navigate to the file 
you've just created. This can be a file exported from viwX on another device, 
or a file with cookie data you've copied from a web browser.
Click on the file and import will start. After import viwX will immediately 
try to refresh the tokens. If everything is OK you'll get a notification 
that you're now signed in. 

If import succeeded but sign in failed, you may want to check your network 
connection. If network was indeed the issue you can just play a video after 
it's been fixed; you don't have to do the import again.

If the option 'Import authentication tokens' is not present, you'll have to 
update viwX to version 1.6.0 or higher. Visit 
[readme](https://github.com/dimkroon/itvx-for-kodi/blob/main/README.md#installation)
for detail installation instruction.


Still having issues?
====================
Head for help to 
[viwX's support thread](https://forum.kodi.tv/showthread.php?tid=374239) on 
the Kodi forum. Please state clearly what problem you have. If it's related 
to copying browser cookies be sure to let us know what browser you use. If 
you encounter issues with exporting, or importing files, or any other issues 
with viwX, please do not forget to post a link to a 
[debug log](https://kodi.wiki/view/Log_file). 

**NEVER post your cookies or authentication tokens in the forum or on any other 
web site.**
