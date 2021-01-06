* [Mozilla Firefox](#firefox)  
* [Google Chrome](#chrome)
* [Kiwi Browser (Android)](#kiwi)

<a name="firefox"/>

## Mozilla Firefox
1. Go to [extension page](https://addons.mozilla.org/en-US/firefox/addon/vocabulary-to-google-sheet/) and click "Add to Firefox".

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-1.png)

2. Firefox will ask whether you agree with permissions you grant to the extension.  
Extension requires this permission: "Access your data for all websites". This permission is required for the extension in order to be able to add [Save] links to dictionary websites. Since the list of sites is set dynamically from a [config file](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/common/sites-settings.js), the extension requires this permission for "all websites" rather that for some specific ones.  
_Accept the dialog by clicking "Add"._

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-2.png)

3. Go to **Settings** -> **Add-ons**.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-3.png)

4. On _Vocabulary to Google Sheet add-on_ click on **...** button and then click **Preferences**.

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-4.png)

5. You will see the extension preferences dialog:

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-5.png)

6. Let's suppose you have a Google Sheet like the one below. You need to copy its id: on the screenshot its highlighted:

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-6.png)

7. Do the following:
> * insert the copied id to _Spreadsheet ID_ input
> * select _Save URLs_ checkbox, if you want to save the link to the dictionary page alongside the sentence
> * edit names of sheets if in your Google Sheet they are named differently
> * click **Save** to save the preferences
> * click **Reload site settings** to update the sentences parser rules to the latest version (rules might be updated independently from the browser extension in order to quicken possible updates)

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-7.png)

8. Let's check that everything works. Go to [Cambridge Dictionary](https://dictionary.cambridge.org/dictionary/english/car). You should see [Save] links there:

![](https://github.com/fertkir/vocabulary-to-google-sheet/blob/main/wiki/firefox-install-8.png)

<a name="chrome"/>

## Google Chrome

<a name="kiwi"/>

## Kiwi Browser