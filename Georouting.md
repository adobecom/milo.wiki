<p>In order for GeoRouting to work properly, you'll need to know or add several things in your milo-college application.&nbsp;</p><h2>Config</h2><p>in your scripts.js file, there are two options that you can configure in the config object for the georouting:&nbsp;</p>

Key | Possible Values | Default Value | What it does
-- | -- | -- | --
georouting | 'on', 'off' | 'off' | This turns georouting on or off. If you don't turn it on, the modal will never appear
fallbackRouting | 'on', 'off' | 'off' | this enables fallback links if localized sibling pages don't exist. If you're on adobe.com/examplePage for example and are located in Switzerland, the georouting modal would show you a link to adobe.com/ch_de/examplePage.If this swiss link leads to a sibling page which doesn't exist though, then fallbackRouting would make the modal show you a swiss link leading to the site root of that locale, so adobe.com/ch_de/ .If fallbackRouting is turned off and a localized sibling page doesn't exist, then we won't display the link. If there are no links to sibling pages to display, then we won't display the modal.

<p><br /></p><p><img class="confluence-embedded-image" title="Web Platform 4.0 &gt; GeoRouting Dev Documentation &gt; Screenshot 2022-12-19 at 18.23.38.png" draggable="false" height="98" src="https://wiki.corp.adobe.com/download/attachments/2774895339/Screenshot%202022-12-19%20at%2018.23.38.png?version=1&amp;modificationDate=1671470902080&amp;api=v2" data-image-src="/download/attachments/2774895339/Screenshot%202022-12-19%20at%2018.23.38.png?version=1&amp;modificationDate=1671470902080&amp;api=v2" data-unresolved-comment-count="0" data-linked-resource-id="2774895285" data-linked-resource-version="1" data-linked-resource-type="attachment" data-linked-resource-default-alias="Screenshot 2022-12-19 at 18.23.38.png" data-base-url="https://wiki.corp.adobe.com" data-linked-resource-content-type="image/png" data-linked-resource-container-id="2774895339" data-linked-resource-container-version="1" data-location="Web Platform 4.0 &gt; GeoRouting Dev Documentation &gt; Screenshot 2022-12-19 at 18.23.38.png" data-image-height="98" data-image-width="319" /></p><h2>locales</h2><p>In your scripts.js, you also have a locales object. Make sure you add all the locales, for which you want Georouting to work with. Authors will configure what text and link text will belong with each locale in the georouting.xlsx file at the root of your sharepoint project.&nbsp;</p><p><img class="confluence-embedded-image" title="Web Platform 4.0 &gt; GeoRouting Dev Documentation &gt; image2022-12-19_18-28-11.png" draggable="false" height="198" src="https://wiki.corp.adobe.com/download/attachments/2774895339/image2022-12-19_18-28-11.png?version=1&amp;modificationDate=1671470902003&amp;api=v2" data-image-src="/download/attachments/2774895339/image2022-12-19_18-28-11.png?version=1&amp;modificationDate=1671470902003&amp;api=v2" data-unresolved-comment-count="0" data-linked-resource-id="2774895335" data-linked-resource-version="1" data-linked-resource-type="attachment" data-linked-resource-default-alias="image2022-12-19_18-28-11.png" data-base-url="https://wiki.corp.adobe.com" data-linked-resource-content-type="image/png" data-linked-resource-container-id="2774895339" data-linked-resource-container-version="1" data-location="Web Platform 4.0 &gt; GeoRouting Dev Documentation &gt; image2022-12-19_18-28-11.png" data-image-height="198" data-image-width="379" /></p><p><br /></p>In order for GeoRouting to work properly, you'll need to know or add several things in your milo-college application. 

Config

in your scripts.js file, there are two options that you can configure in the config object for the georouting: 

Key	Possible Values	Default Value	What it does
georouting	'on', 'off'	'off'	This turns georouting on or off. If you don't turn it on, the modal will never appear
fallbackRouting	'on', 'off'	'off'	

this enables fallback links if localized sibling pages don't exist. If you're on [adobe.com/examplePage](http://adobe.com/examplePage) for example and are located in Switzerland, the georouting modal would show you a link to [adobe.com/ch_de/examplePage](http://adobe.com/ch_de/examplePage).

If this swiss link leads to a sibling page which doesn't exist though, then fallbackRouting would make the modal show you a swiss link leading to the site root of that locale, so [adobe.com/ch_de/](http://adobe.com/ch_de/) .

If fallbackRouting is turned off and a localized sibling page doesn't exist, then we won't display the link. If there are no links to sibling pages to display, then we won't display the modal.




locales

In your scripts.js, you also have a locales object. Make sure you add all the locales, for which you want Georouting to work with. Authors will configure what text and link text will belong with each locale in the georouting.xlsx file at the root of your sharepoint project.