* [Mozilla Firefox (desktop)](#firefox)  
* [Google Chrome (desktop)](#chrome)
* [Android (Kiwi Browser or Yandex Browser)](#kiwi)

<a name="firefox"/>

## Mozilla Firefox (desktop)
1. Go to [extension page](https://addons.mozilla.org/en-US/firefox/addon/vocabulary-to-google-sheet/) and click "Add to Firefox".

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-1.png)

2. Firefox will ask whether you agree with permissions you grant to the extension.  
Extension requires this permission: "Access your data for all websites". This permission is required for the extension in order to be able to add [Save] links to dictionary websites. Since the list of sites is set dynamically from a [config file](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/common/sites-settings.json), the extension requires this permission for "all websites" rather that for some specific ones.  
_Accept the dialog by clicking "Add"._

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-2.png)

3. Go to **Settings** -> **Add-ons**.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-3.png)

4. On _Vocabulary to Google Sheet add-on_ click on **...** button and then click **Preferences**.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-4.png)

5. You will see the extension preferences dialog (see the screenshot below). Also a new window will be opened, where you'll be asked to log in to your Google account. If it hasn't opened, try clicking on a Spreadsheet selection dropdown.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-5.png)

6. After that you'll need to allow the browser extension to:
* _See information about your Google Drive files_.
* _See, edit, create and delete your spreadsheets in Google Drive_.
<p float="left">
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-6.png" width="400" />
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-7.png" width="400" /> 
</p>

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-8.png)

7. In extension preferences do the following:
* select a spreadsheet where you want to save sentences (you'll be provided with a list of all the spreadsheets you can edit)
* select _Save URLs_ checkbox, if you want to save the link to the dictionary page alongside the sentence
* edit names of sheets if in your Google Sheet they are named differently
* click **Save** to save the preferences
* click **Reload site settings** to update the sentences parser rules to the latest version (rules might be updated independently from the browser extension in order to quicken possible updates)

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-5.png)

8. Let's check that everything works. Go to [Cambridge Dictionary](https://dictionary.cambridge.org/dictionary/english/car). You should see **[Save]** links there. Click on the first one.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-9.png)

9. The dialog will close and you will see that **[Save]** link became **Saved**.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-11.png)

10. Check that the sentence has been added to our Google Sheet:

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-12.png)

11. Congratulations!

<a name="chrome"/>

## Google Chrome (desktop)
1. Go to [extension page](https://chrome.google.com/webstore/detail/vocabulary-to-google-shee/iihhhbkpnemncnmefhffhfiecmilppnf) and click "Add to Chrome".

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/chrome-install-1.png)

2. Chrome will ask whether you agree with permissions you grant to the extension.  
Extension requires this permission: "Read and change all your data on the websites you visit". This permission is required for the extension in order to be able to add [Save] links to dictionary websites. Since the list of sites is set dynamically from a [config file](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/common/sites-settings.json), the extension requires this permission for "all websites" rather that for some specific ones.  
_Accept the dialog by clicking "Add extension"._

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/chrome-install-2.png)

3. Go to **Extensions** -> **Vocabulary to Google Sheet** -> **Options**.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/chrome-install-3.png)

4. You will see the extension preferences dialog (see the screenshot below). Also a new window will be opened, where you'll be asked to log in to your Google account. If it hasn't opened, try clicking on a Spreadsheet selection dropdown.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/chrome-install-4.png)
![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/chrome-install-4-1.png)

5. After that you'll need to allow the browser extension to:
* _See information about your Google Drive files_.
* _See, edit, create and delete your spreadsheets in Google Drive_.
![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/chrome-install-4-2.png)

6. In extension preferences do the following:
* select a spreadsheet where you want to save sentences (you'll be provided with a list of all the spreadsheets you can edit)
* select _Save URLs_ checkbox, if you want to save the link to the dictionary page alongside the sentence
* edit names of sheets if in your Google Sheet they are named differently
* click **Save** to save the preferences
* click **Reload site settings** to update the sentences parser rules to the latest version (rules might be updated independently from the browser extension in order to quicken possible updates)

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/chrome-install-4.png)

7. Let's check that everything works. Go to [Cambridge Dictionary](https://dictionary.cambridge.org/dictionary/english/car). You should see **[Save]** links there. Click on the first one.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/chrome-install-6.png)

8. The dialog will close and you will see that **[Save]** link became **Saved**.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/chrome-install-9.png)

9. Check that the sentence has been added to our Google Sheet:

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-12.png)

10. Congratulations!

<a name="kiwi"/>

## Android
1. Install [Kiwi Browser](https://play.google.com/store/apps/details?id=com.kiwibrowser.browser) or [Yandex Browser](https://play.google.com/store/apps/details?id=com.yandex.browser) if you haven't installed any of them yet.

2. On your smartphone in Kiwi/Yandex browser go to the [extension page](https://chrome.google.com/webstore/detail/vocabulary-to-google-shee/iihhhbkpnemncnmefhffhfiecmilppnf) and click "Add to Chrome". The browser will ask whether you agree with permissions you grant to the extension. Accept the dialog.
<p float="left">
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-0-1.jpg" width="400" />
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-0-2.jpg" width="400" /> 
</p>

3. Further steps will be described for Kiwi Browser, but they are similar for any other. Go to **Settings** -> **Extensions**.

<img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-1.jpg" width="400" />

4. You will see that you have the extension installed. Click **Details**

<img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-3-1.jpg" width="400" />

6. Open **Extension options**.

<img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-4.jpg" width="400" />

7. The extension preferences dialog will be opened. Also will be opened a Google login dialog. Please log in.
<p float="left">
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-5.jpg" width="400" />
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-6.jpg" width="400" /> 
</p>

8. After that you'll need to allow the browser extension to:
* _See information about your Google Drive files_.
* _See, edit, create and delete your spreadsheets in Google Drive_.
<p float="left">
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-7.jpg" width="400" />
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-8.jpg" width="400" /> 
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-9.jpg" width="400" /> 
</p>

9. In extension preferences do the following:
* select a spreadsheet where you want to save sentences (you'll be provided with a list of all the spreadsheets you can edit)
* select _Save URLs_ checkbox, if you want to save the link to the dictionary page alongside the sentence
* edit names of sheets if in your Google Sheet they are named differently
* click **Save** to save the preferences
* click **Reload site settings** to update the sentences parser rules to the latest version (rules might be updated independently from the browser extension in order to quicken possible updates)
<p float="left">
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-10.jpg" width="400" />
  <img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-11.jpg" width="400" /> 
</p>

10. Let's check that everything works. Go to [Cambridge Dictionary](https://dictionary.cambridge.org/dictionary/english/car). You should see **[Save]** links there. Click on the first one.

<img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-12.jpg" width="400" />

11. The dialog will close and you will see that **[Save]** link became **Saved**.

<img src="https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/kiwi-install-13.jpg" width="400" />

12. Check that the sentence has been added to our Google Sheet:

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-12.png)

13. Congratulations!