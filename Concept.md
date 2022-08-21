# Goal
Android widget to display a webpage or part of a webpage.
More keywords: clipping webview widget, crop webwidget, partial webpage.

Display the charts as a widgets found on this page:
https://www.met.hu/idojaras/elorejelzes/valoszinusegi/

# Idea 1

Take an URL to load and a Dom Selector that can be used to replace the body with the contents that match this selector.
Hopefully this could be implemented with injecting a script to the WebView.

Related ideas:
- Support multiple matches for the DOM selector (e.g. "div.item" would yield all items not just the first one)
- Support preserving empty parent nodes while replacing the body with the contents
- Javascript parameter to be executed before and/or after the DOM based selection
- CSS parameter to be applied

# Idea 2

Take a dynamic URL that allows some parameters.
E.g.https://www.met.hu/img/dewb/dewb$YYYY$MM$DD_0000+$LOCATION.png

# Idea 3

Take an URL and a set of commands to execute.
E.g. Load page, extract `src` of a given image that matches the selector, display image with the scraped src (without any WebView).
Could be extended with more commands in the future, e.g. load page, click button, extract text, display text.

# Orthogonal ideas

- Refresh content
  - Parameter to specify refresh rate, allow disabling auto refresh.
  - Add a button to manually refresh.
  - Different refresh rate on wifi / mobile net.
- Create some wizard that allows specifying what to do.

# Potential alternatives
- https://play.google.com/store/apps/details?id=fahrbot.apps.metawidget
  - outdated
  - hard-to-use UI based mechanism for selection
  - could not make it work
- https://play.google.com/store/apps/details?id=com.urysoft.widgery
  - Just to display a single page as a webview.