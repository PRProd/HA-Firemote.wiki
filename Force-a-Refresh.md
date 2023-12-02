# Sticky cache is a blessing and a curse
Home Assistant has a very sticky cache.  Sometimes, it's so sticky that [conventional cache clearing methods](https://www.hellotech.com/guide/for/how-to-clear-cache-chrome-safari-firefox-edge) don't work the first or second time you try them.  I've even seen cases where cache from several weeks ago somehow manages to show up and then disappear, which shouldn't even be possible.

I'm not entirely sure how the Home Assistant devs were able to make the cache so sticky, but I can guarantee you they made it that way so that we can all experience the tremendous speed boosts and responsiveness that a good caching system provides.  [It's not a bug, it's a feature](https://otb.cachefly.net/wp-content/uploads/2015/07/nerdiest-joke-ever-volkswagon-bug-with-feature-vanity-plate.jpg).

So, how do we clear that sticky persistent cache?
<br><br>
## Try this First (easy)
 1. If you are interacting with Home Assistant through a web browser, try clicking on the browser's refresh button.
 2. If the refresh button didn't work, [try clearing the browser's cache](https://www.hellotech.com/guide/for/how-to-clear-cache-chrome-safari-firefox-edge) and then click the refresh button once more
<br><br>
## Try this Next (takes a minute or two)
Restart your Home Assistant instance
 1. Click on **Settings**
 2. Click on **System**
![image](https://github.com/PRProd/HA-Firemote/assets/25486599/f2bfeded-3fe4-46ab-9db0-d7ad2ff8f195)
 3. Click the Power Icon in the upper right hand corner
 4. In the menu that pops up, click on **Restart Home Assistant**
![image](https://github.com/PRProd/HA-Firemote/assets/25486599/d2eb0f37-850e-489a-a72f-5fc83f10d354)
 5. A confirmation box will appear.  Click on **RESTART**

![image](https://github.com/PRProd/HA-Firemote/assets/25486599/9f2f5a70-1b88-4196-a421-c07ae064bf92)

At this point, Home Assistant will take a moment to restart.  Depending on your system setup, this could take a minute or two.  After it comes back, check to see if your issue has been resolved.
<br><br>
## This WILL clear the cache if all else fails
Depending on how you interact with Home Assistant, you will want to choose the option below that best fits your use case.

### Chrome / Chromium
First, I open the chromium developer tools.  This can be done one of three ways:
 - Right-click anywhere in your browser window, then scrolldown to "Inspect"
 - Click the three dots in the upper right hand corner, choose "More Tools" and then "Developer Tools" 
 - Hold down Ctrl + Shift and press I (i for inspect)
 
![image](https://user-images.githubusercontent.com/25486599/232095972-c692d2fc-06ac-493c-8f0c-864c9ddb849f.png)<br>
![image](https://user-images.githubusercontent.com/25486599/232096262-619d51a7-45dd-4447-ace4-1091bb8cf88e.png)
<br><br>
With the developer tools open, open the Network tab and check the box marked "Disable cache"

![image](https://user-images.githubusercontent.com/25486599/232097746-d967ae49-81b8-4dcf-b64c-5dded5eb2550.png)
<br><br>

At this point, If you press F5 or click your browser's refresh button, you will see the the developer tools screen fill with information related to your page re-load.  If you do not see a console window at the bottom of the developer tools, pressing the ESC key will likely toggle it back into view.

![image](https://user-images.githubusercontent.com/25486599/232099397-19d2de34-9268-4f13-a627-8b6566239181.png)
<br><br>

In the console window, you might find some information that could be helpful for you in the future.  For instance, if you ask yourself "Do I actually have Firemote version 2.1.6 installed right now?" you could find that answer in the console window:

![image](https://user-images.githubusercontent.com/25486599/232099901-e7c590f7-73bf-4112-820b-b6f8cb3bad13.png)
<br><br>

These next steps I do to ensure a full proper refresh are quite heavy handed, and it's possible that not all of these steps are required.  I have found that in my setup, this seems to work almost all of the time so it's what I do.

Click on the clear buttons in both the network tab and the console.

![image](https://user-images.githubusercontent.com/25486599/232101121-b6256824-b331-4af5-ab2c-54a9f628e322.png)<br>
![image](https://user-images.githubusercontent.com/25486599/232100813-dbe659ef-8811-4b1b-80c1-b74171045adf.png)<br>
![image](https://user-images.githubusercontent.com/25486599/232101284-777b1ff2-9b41-44fd-83bc-c130dcb94010.png)<br>
<br><br>

Next, I hold down **CTRL + ALT + SHIFT** and then click the browser's reload button<br>
![image](https://user-images.githubusercontent.com/25486599/232101838-336f212d-6c37-4598-a778-8689254af0ad.png)

This seems to be the magic process that works.  It may not be appropriate in every situation, but it works for me.  
<br>
<br>

### iOS Home Assistant App
First, click on "Settings" in your Home Assistant App

Then, select Companion App<br>
![image](https://user-images.githubusercontent.com/25486599/232105189-b2e3dfce-d782-488b-81a3-626760e6dbb1.png)
<br><br>
Next, select Debugging:<br>
![image](https://user-images.githubusercontent.com/25486599/232105467-04ff04b9-595d-4d00-99c5-c85ef7a424a8.png)
<br><br>
Then finally, click on Reset Frontend Cache<br>
![image](https://user-images.githubusercontent.com/25486599/232105678-6a1fc681-3172-4715-9bf6-081a4a736acb.png)

This seems to work most of the time.  If it doesn't work right away, I suggest closing the Home Assistant app and re-opening it.  If it's still not updated, try the above steps again.
<br>
<br>

### Android Home Assistant App
This one is the trickiest for me, I usually have to repeat these steps 2 or 3 times before I get anywhere.  Hopefully I will someday find a better way, but as of today this is what I do.

Swipe the screen from top to bottom to access the pulldown menu.  Click the gear icon to access the settings menu<br>
![image](https://user-images.githubusercontent.com/25486599/232108113-75f1d3be-0182-4fc1-8833-f26be9710364.png)
<br><br>

Next, locate and click on the Apps menu<br>
![image](https://user-images.githubusercontent.com/25486599/232108626-1e6908c2-2b48-4f18-9055-408e94235d32.png)
<br><br>

Then, scroll through your apps until you find the Home Assistant app, then click on it<br>
![image](https://user-images.githubusercontent.com/25486599/232109455-56d21b50-1f04-4e59-9fe4-2e87ee3b24c5.png)
<br><br>

The App Info menu should be open, showing the details for the currently installed Home Assistant App.  Find "Storage" and click on it<br>
![image](https://user-images.githubusercontent.com/25486599/232110537-90eaa785-8659-4b9a-99b7-e177652c3071.png)
<br><br>

You should now see the size of the current app cache, and a button to clear the app's cache.  Click on the "Clear cache" button<br>
![image](https://user-images.githubusercontent.com/25486599/232112193-1fff77b5-227a-45d4-9c5d-48baa206f002.png)
<br><br>

Here is where it gets a little interesting (or frustrating) The screen shows that the cache has been cleared<br>
![image](https://user-images.githubusercontent.com/25486599/232114412-2b3b82fb-7dfc-48dd-9678-1725349e00bf.png)
<br><br>

BUT... if you click back one menu, and step back into this one, you might find this<br>
![image](https://user-images.githubusercontent.com/25486599/232115083-2be2eafa-7031-4c5d-87d2-60952762e4b0.png)
<br><br>

The cache has quickly grown back from zero.  It's nowhere near the size it was when we first got here, but it's not empty either.  I'm uncertain if this behavior is the reason why it sometimes takes multiple tries, a Force Stop, or a device reboot to ultimately show me the updated content, but either way it can be very frustrating.
<br><br>
