Can't wait for an update and want to add an icon to your device yourself? You've come to the right place! Follow the steps below and you'll be sporting a new icon on your springboard in no time.

This [icon request](https://github.com/glasklart/hd/issues/4294) will be used as a reference for this guide.

---

**Step 1:** Assuming you have saved the icon to your computer already, rename it with the name found under the `Bundle ID` heading of a icon request, using the following name pattern:  
`Bundle ID``@2x``.png`

For the reference icon request above the icon name will be `com.runtastic.iphone.me.lite@2x.png`.  
  
![iPhone Icon Name](https://f.cloud.github.com/assets/2236254/277815/46e372da-90d2-11e2-9caf-e7d7be29dd76.png)

-

**Step 2:** Create a new folder, and rename it with the information under the `Bundle ID` heading. (In this case: com.disney.TempleRunOz)

![Bundle ID](https://f.cloud.github.com/assets/2236254/277829/9994b5ca-90d2-11e2-8816-964facf2ee8c.png)

-

**Step 3:** Place the icon inside the folder you just created.

-

**Step 4:** Using a filesystem browser like [iFunBox](http://www.i-funbox.com/) or [DiskAid](http://www.digidna.net/diskaid) or via SSH, navigate to `/Library/Themes/Glasklart Icons.theme/Bundes/`

-

**Step 5:** Add the folder you created into this location (`/Library/Themes/Glasklart Icons.theme/Bundes/`).

-

**Step 6:** On your iDevice, open WinterBoard, deselect and re-select `Glasklart Icons`, and respring.   

---

You should now have the icon successfully added, if not you can troubleshoot the problem by making sure you've named things appropriately. If that doesn't work, you may want to post on comment on the icon request. Others can help you fix the problem and we will be able to get the icon properly added to the theme.

---

**Note:** You can also use [iFile](http://cydia.saurik.com/package/eu.heinelt.ifile) (from Cydia) to accomplish this if you know your way around the filesystem.


    Created By @MagnaMike