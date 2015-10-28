# Canonical models

1. Basic model with pens and fast-living rats  
     http://concord-consortium.github.io/sepa-models/pens.html
2. Model with pens and slow-living rats  
     http://concord-consortium.github.io/sepa-models/lifespan.html
3. Field model with fast-living rats  
     http://concord-consortium.github.io/sepa-models/pens.html
4. Authoring model: clone of (1) above, with JSON authoring  
     http://concord-consortium.github.io/sepa-models/authoring.html

# Authoring

1. Modify the authorable properties at http://concord-consortium.github.io/sepa-models/authoring.html until the model behaves the way you want it.
2. Select "View Text" in the authoring window, and copy the JSON to a new file
3. Go to https://github.com/concord-consortium/sepa-models/tree/gh-pages and click on the html file you want to base you model off of (either pens.html or field.html)
4. Click the Raw button at top, and copy the text to a new file
5. Copy and paste the JSON from step 2 to replace after `// **** AUTHORS: Replace from here ***`
6. Go back to https://github.com/concord-consortium/sepa-models/tree/gh-pages, click the + link under the yellow bar at the top to start a new file
7. Copy and paste the file you created, give it a name with `[some-name].html`, find it at http://concord-consortium.github.io/sepa-models/some-name.html  
   If you are making a field model, name the file `[some-name]-field.html`

### Notes

* If you make the model at the authoring page into a field model, the rats will still start on the left, and there will be two graphs. When you copy field model and insert the authored config, it will place the rats correctly and have just one graph.
