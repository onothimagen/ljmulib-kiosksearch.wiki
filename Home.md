# About _ljmulib-kiosksearch_!

This is a POC of a simplified search suitable for kiosk search terminals at library sites. 

Using this interface, the form preselects a site (based on appending the site name to the URL querystrying), and by default preselects items of type "Book". Beyond this it does not try to reflect the full complexity of Primo advanced search options, which are best left to the default Primo interface. This interface simply manipulates the URL parameters of a standard Primo search, to achieve the same result as if the Location and Resource Type fields were set manually in the default interface.

You can trial it for each preset site:
`
* Aldham: [https://onothimagen.github.io/ljmulib-kiosksearch/?aldham](https://onothimagen.github.io/ljmulib-kiosksearch/?aldham)
* Avril: [https://onothimagen.github.io/ljmulib-kiosksearch/?avril](https://onothimagen.github.io/ljmulib-kiosksearch/?avril)
* Marsh: [https://onothimagen.github.io/ljmulib-kiosksearch/?marsh](https://onothimagen.github.io/ljmulib-kiosksearch/?marsh)

Current version opens the Primo search in a new browser window: script can easily be tweaked to launch in same window - approach depends on features of Kiosk Browser and implementation.

Possible next developments:

* Add discreet link to Advanced Search
* Paramaterise option to open in current or new browser window