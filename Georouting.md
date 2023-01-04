<p>In order for GeoRouting to work properly, you'll need to know or add several things in your milo-college application.&nbsp;</p><h2>Config</h2><p>in your scripts.js file, there are two options that you can configure in the config object for the georouting:&nbsp;</p>

Key | Possible Values | Default Value | What it does
-- | -- | -- | --
geoRouting | 'on', 'off' | 'off' | This turns georouting on or off. If you don't turn it on, the modal will never appear
fallbackRouting | 'on', 'off' | 'off' | this enables fallback links if localized sibling pages don't exist. If you're on adobe.com/examplePage for example and are located in Switzerland, the georouting modal would show you a link to adobe.com/ch_de/examplePage.If this swiss link leads to a sibling page which doesn't exist though, then fallbackRouting would make the modal show you a swiss link leading to the site root of that locale, so adobe.com/ch_de/ .If fallbackRouting is turned off and a localized sibling page doesn't exist, then we won't display the link. If there are no links to sibling pages to display, then we won't display the modal.

![image](https://user-images.githubusercontent.com/115231412/210555062-ba39c0d8-fd03-4916-a7b2-60616749ba7e.png)


<h2>locales</h2><p>In your scripts.js, you also have a locales object. Make sure you add all the locales, for which you want Georouting to work with. Authors will configure what modal text and modal link text will appear for each locale in the georouting.xlsx file at the root of your sharepoint project.&nbsp;</p>

![image](https://user-images.githubusercontent.com/115231412/210555333-bc1220b4-59aa-4e57-ae80-f87e162c213f.png)

