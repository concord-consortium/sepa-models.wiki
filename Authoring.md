# Canonical models

1. Basic model with pens
     http://concord-consortium.github.io/sepa-models/pens.html
2. Basic field model
     http://concord-consortium.github.io/sepa-models/field.html
3. Pens with rats that age more slowly (in real time, that is)
     http://concord-consortium.github.io/sepa-models/lifespan.html
3. Authoring model: clone of (1) above, with JSON authoring  
     http://concord-consortium.github.io/sepa-models/authoring.html

# Authoring
You can make a new model from an existing one by 
- viewing source
- copy/paste into the field on the authoring page
- tweak code until happy
- copy/paste into a new file
- follow publishing directions below

## Properties that are authorable

>The annotations below will throw errors, so do not copy/paste from here into the authoring page.  

{  
  "populationGenetics": {  
>// minimum number of rats with the genotype specified.  
// could specify entire population this way.  

    "a:DR,b:DR": 2,  
>// note that the freqs of other alleles on these rats will be done  
// according to the rules below for freq  

    "a:DR,a:DY,a:dbb,b:dbb": 2  
  },  
  "allele frequencies": {  
>// left over rats and alleles that are not specified above   

    "DR": 1, 	 // this is a 4:1 freq of drb to DR when not specified above (red allele red)  
    "drb": 4,	 // red allele black  
    "DY": 1,  
    "dyb": 4,  
    "DB": 1,  
    "dbb": 4  
  },  
  "startingRats": 20,  
>// these affect probability that the rats will get diabetes after sugar starts.  
// time step is something small. get a feel for this.  

  "diabetes": {  
    "red": {  

>// for the red gene, probability of getting diabetes, per time step  

      "none": 0, 	 // no risk (red) alleles (homozygous black)  
      "level1": 0.167, 	 // probability with 1 risk allele (heterozygote)  
      "level2": 0.25 	 // 2 risk alleles (homozygous red)
    },  
    "yellow": {  
      "none": 0,  
      "level1": 0.167,  
      "level2": 0.25  
    },  
    "blue": {  
      "none": 0,  
      "level1": 0.167,  
      "level2": 0.25  
    }  
  },  

  "chart": {  

>// this controls which graphs are available via the drop-down menu

    "options": [  
      "diabetes",  
      "weight",  
      "risk",  
      "diabetesTime"  
    ]  
  },  

>// these control whether/when the sim auto-stops and the popup message.

  "timeLimit": 60,
  "timeLimitTitle": "Time!",  
  "timeLimitMessage": [  
    "Sup?",  
    "Hi."  
  ],  

>// below choses layout and speed of a rats lifetime.

  "environment": "pens",  	// or field  
  "species": "fast"		// if slow, you get the lifespan version   
}  
    
  

## Publishing the authored model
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
