Verify Icon Hasn't Already Been Submitted
---------------------------------------------------------------------

Before _all_ icon requests, do the following:

### Step 1: Check For Existing Issues ###

Search for the app name in the [issue tracker](https://github.com/glasklart/hd/issues).

![Search](https://f.cloud.github.com/assets/2236254/473695/e8c4936a-b754-11e2-8465-5142fb14e239.png)

If it exists, add a comment describing what you think the problem is _to the
existing issue._ If the issue is currently closed, don't worry; if necessary,
we'll reopen it.

### Step 2: Check For Existing Icons ###

If `Check For Existing Issues` doesn't find anything, use Github's [file finder](https://github.com/glasklart/hd/find/master), Type in the name of an app to see if it
exists.

If the icon exists, but you think there's a problem with the current icon, leave a comment on the current issue letting us know what you think the problem is, we will re-open the issue to evaluate the solutions.

If you have any additional information, such as how to fix the issue, we
would be grateful if you'd supply that.

### Step 3: Fill Out A 'New Icon Request' ###

If you still can't find the item, you are now able to fill out a typical
[New Icon Request](https://github.com/glasklart/hd/wiki/How-to-Submit-an-Icon-Request#wiki-new-icon-request). Only 1 icon request per issue.
__Issues with multiple icon requests will be closed.__

![10 Icon Requests](https://f.cloud.github.com/assets/2236254/320976/ad2f5bfa-9981-11e2-9143-55e3e2dfa563.png)


New Icon Request
---------------------------------------------------------------------

While we've tried to make this as simple a process as possible, tracking
down all the information needed for an icon request is not for the faint of
heart.  Please read _everything_ below before continuing.

**If your request does not meet our requirements, it _will be closed_.**

If the icon has not already been requested, enter an issue title with
**only** the name of the application, such as:

    Find My Friends

Do not enter anything like the following:

  * `Requesting Find Friends!!!!1!!`
  * `ZOMG I would <3 you forEVAH if you did this one! :)`
  * `I can't Find My Friends! Can you help!?!?!?`
  * `URGENT!! YOU MUST DO THIS FOR ME OR I'LL DIE OF DYSENTERY!`

**How do I find the exact name of my application?** Use the `Name` value
from [Step 2](https://github.com/glasklart/hd/wiki/How-to-Submit-an-Icon-Request#wiki-step-2-of-3-create-a-well-formed-request)

### Tracking Down Needed Information ###

We have made great strides in making this as painless a process as possible.  If you
follow the exact steps outlined below, you will have a valid request.  However, if
you do not give us an icon request in the exact format we're looking for, _your
request **will** be closed._

This is important because if we need to go back and run an automated script to
parse all of the issues and put them into a database, we need them to be consistently
formatted.  Thank you for your cooperation.

Because it's quite complex, it may be easier if we show you what [a properly executed
icon request looks like](https://github.com/glasklart/hd/issues/1297).

#### Getting Started with AppInfo ####

The easiest way to find all of the metadata we need is to
download [AppInfo](http://modmyi.com/cydia/package.php?id=37153) from Cydia.

#### Step 1 of 3: Find the iTunes ID ####

Open AppInfo and choose the app you're requesting an icon for.  Example:

![AppInfo Example](https://f.cloud.github.com/assets/2068130/1154951/4cbfa84e-1f5d-11e3-933e-2eb96c3f809e.png)

Locate the line that says `Item ID`.  That is the iTunes ID and it will be used in the
next step.

[What do I do if the Item ID is blank?](https://github.com/glasklart/hd/wiki/How-to-Submit-an-Icon-Request#wiki-troubleshooting-finding-blank-itunes-ids)

#### Step 2 of 3: Create a Well-Formed Request ####

<img src="https://f.cloud.github.com/assets/2068130/344942/686a04c8-9e10-11e2-8b1f-d2b91048170c.png" width="320" align="right" />

1. Open [this page](http://getart.dreamnet.at) in a new tab.
2. Enter the iTunes ID you acquired from Step 1 in the field provided.
3. Press "Grab data!"

Assuming the iTunes ID is valid, you'll see a page with a text field and (hopefully) a big image of the artwork. If the image looks like the link is broken, no worries, sometimes iTunes provides only a .tif-image which can't be shown by all browsers.

Copy the entire contents of the text area *as it is* and paste it into the issue you've opened.

**It is VERY important that you paste it _at the very top_ of the icon request.**

Once you've done that, there will be three lines that will not be filled out yet.

    iPhone Icon Name: ### THIS IS FOR GLASKLART MAINTAINERS DO NOT CHANGE THIS LINE ###
<br/>

    Accepted Artwork:
    ### THIS IS FOR GLASKLART MAINTAINERS DO NOT MODIFY THIS LINE OR WRITE BELOW IT. CONTRIBUTIONS AND COMMENTS SHOULD BE IN A SEPARATE COMMENT. ###

and

    Icon Names: ### PLEASE FILL THIS OUT ###

You're now ready for the final step.

#### Step 3 of 3: Find PNG Icon Names ####

Go back to AppInfo to your app and locate the entry for `IconFiles`.

Take this entire line and _exactly_ copy it onto the `Icon Names` line from
**Step 2**. For RunKeeper, the line would go from this:

    Icon Names: ### PLEASE FILL THIS OUT ###

to this:

    Icon Names: Icon.png | Icon@2x.png | Icon-72.png | Icon-Small.png | Icon-Small@2x.png

[What do I do if `IconFiles` is 'Unknown'?](https://github.com/glasklart/hd/wiki/How-to-Submit-an-Icon-Request#wiki-troubleshooting-finding-unknown-png-icon-names)

#### You're Done! ####

Finally hit 'Submit new issue' and we'll verify your request as soon as possible.
(It should looks something like this [issue] (https://github.com/glasklart/hd/issues/1))

Thanks for helping to make Glasklart even more awesome!

#### Troubleshooting: Finding Unknown PNG Icon Names ####

If AppInfo tells you that `IconFiles` is 'Unknown', scroll down to the bottom
of that screen and tap 'Open in iFile'.

Once iFile opens, in the list of files should be a folder with the name of
your app (in the above example it would be `RunKeeper.app`). You'll want to
tap on that folder.

In the folder that opens, you'll see a long list of files.  You're looking for
one called `Info.plist`. Tap on that.

iFile will ask you what you want to open the file with. Choose 'Property List
Viewer'.

When Property List Viewer opens, scroll down until you find an entry called
`CFBundleIconFile`. The value on the righthand side is what you will enter for
the `PNG Icon Name` when creating your icon request.

#### Troubleshooting: Finding PNG Icon Names "by Hand" ####

If AppInfo dosen't show icon names and there is also no useful entry in the `Info.plist` you can try to find the icon names by hand.

To do this, open AppInfo, tap on the app you want to request, scroll to the bottom and tap on 'Open in iFile'.

Once iFile opens, in the list of files should be a folder with the name of
your app (in the above example it would be `RunKeeper.app`). Tap on that folder.

Now you get a (maybe) huge list of files and folders which you have to search for icon files. Common Icon names are: `icon@2x.png`, `Icon@2x.png`, `114.png`, `114x114.png`, `Icon-114.png`, `Icon.png` (for older apps), `Icon-57x57@2x.png`, `App-Icon_57x57@2x.png`, `IconiPhone4.png`, ... and so on ...

Please list all file names you have found in you icon request.

#### Troubleshooting: Finding Blank iTunes IDs ####

The only reason we've found for AppInfo to have a blank `ItemID` field, is
if you've pirated the app.  We don't condone piracy, but occasionally an app
must be installed outside of the App Store ecosystem. For example, if it was
pulled from the store, or the newest version has a bug that makes it unusable.

In those cases, to find the iTunes ID you'll want to:

* Open the iTunes Store
* Navigate to the app you want to make a request for
* Right click on the name of the app
* Choose "Copy Link"
* Paste the link somewhere and look at it

The link will look something like this:

    https://itunes.apple.com/us/app/runkeeper-gps-track-running/id300235330?mt=8

The iTunes ID is everything after the 'id' and before the '?'. In this case:

    300235330

### Example ###

To view an example icon request with all the necessary information,
view issue [#1297](https://github.com/glasklart/hd/issues/1297).