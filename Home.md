**_ljmulib-kiosksearch_** demonstrates a super-simplified search, potentially suitable for kiosk search terminals at library sites. 

This interface simply manipulates the URL parameters of a standard Primo search, to achieve the same result as if the Location and Resource Type fields were set manually in the default interface forms.

**N.b. deployed code currently broken, needs updating to reflect changes to facets in target Primo**

You can trial it for each preset site:
`
* Aldham: [https://onothimagen.github.io/ljmulib-kiosksearch/?aldham](https://onothimagen.github.io/ljmulib-kiosksearch/?aldham)
* Avril: [https://onothimagen.github.io/ljmulib-kiosksearch/?avril](https://onothimagen.github.io/ljmulib-kiosksearch/?avril)
* Marsh: [https://onothimagen.github.io/ljmulib-kiosksearch/?marsh](https://onothimagen.github.io/ljmulib-kiosksearch/?marsh)

Current version opens the Primo search in a new browser window: tweak script to launch in same window, depending deployment requirements.

Possible next developments:

* Add discreet link to Advanced Search
* Paramaterise option to open in current or new browser window