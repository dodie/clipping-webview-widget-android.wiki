Android widget to display a webpage or part of a webpage.
More keywords: clipping webview widget, crop webwidget, partial webpage.

Goal: display the charts as a widgets found on this page:
https://www.met.hu/idojaras/elorejelzes/valoszinusegi/

Widget parameters:
- URL: webpage to load
- DOM Selector (optional): after page load, replace the body with the contents that match this selector. Hopefully this could be implemented with injecting a Javascript.
 
Future ideas
- Dynamic URL parameters: allow using expressions in the URL.
- Refresh content
  - Parameter to specify refresh rate, allow disabling auto refresh.
  - Add a button to manually refresh.
  - Different refresh rate on wifi / mobile net.
- Replacing content
  - Support multiple matches for the DOM selector (e.g. "div.item" would yield all items not just the first one)
  - Support preserving empty parent nodes while replacing the body with the contents
  - Javascript parameter to be executed before and/or after the DOM based selection
  - CSS parameter to be applied
  - Support multiple steps (e.g. login then crop on the next page)

Potential alternatives:
- https://play.google.com/store/apps/details?id=fahrbot.apps.metawidget
  - outdated
  - hard-to-use UI based mechanism for selection
  - could not make it work
- https://play.google.com/store/apps/details?id=com.urysoft.widgery
  - Just to display a single page as a webview.