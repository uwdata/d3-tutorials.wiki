Highly recommended topics are **bolded**.


### HTML, CSS 

- **Basics:**
  - **Mozilla Develop Network ([HTML](https://developer.mozilla.org/en-US/learn/html), [CSS](https://developer.mozilla.org/en-US/learn/css)).**
  - Learn about [CSS Flexbox](http://css-tricks.com/snippets/css/a-guide-to-flexbox/), [Normalize.css](http://necolas.github.io/normalize.css/)
  - [CSS Zen Garden](http://www.csszengarden.com/)

- Extras
  - [Sass](http://sass-lang.com/) is easy to learn and powerful way to write
  - [Compass](http://compass-style.org/) contains a lot of reusable patterns for scss. 
  - [Twitter Bootstrap](getbootstrap.com) and [Foundation](http://foundation.zurb.com/) are popular templates.  

### Javascript

- **Fundamental JavaScript Concepts**
  - **[Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript)**
  - **[JavaScript Garden](http://bonsaiden.github.io/JavaScript-Garden/)** is a good reference to language quirks and gotchas.

- __Debugging__: 
  - Learn to use **[the Webkit Inspector](http://jtaby.com/blog/2012/04/23/modern-web-development-part-1)** (or Firebug if you’re a firefox fan.)
    - *Learn useful short keys* – the basic one is *cmd+shift+I* for opening inspector.  Then you can learn more by clicking the gear button on the bottom right and see the shortcuts tab
  - __Use a linter to avoid syntactic bugs such as [JSHint](http://www.jshint.com/)__. (gjslint, jslint are the other two alternatives.)

- To write modular code, consider [Browserify](http://browserify.org) or [AMD](https://github.com/amdjs/amdjs-api/wiki/AMD) and [requirejs](http://requirejs.org). 

- More Style Guides
  - [JavaScript: The Good Parts](http://www.amazon.com/JavaScript-Good-Parts-Douglas-Crockford/dp/0596517742) is a popular classic but it has also been criticized as a bit too religious!
  - [Addy Osmani's list of good JavaScript style guide](https://plus.google.com/+AddyOsmani/posts/h37ZvatmKqV)


- Useful Library
  - [Lodash](https://github.com/lodash/lodash), a utility library, is helpful for writing javascript with functional programming paradigm.  However, sometimes d3 helpers are enough.   (Note: Lodash is an arguably better fork of [underscore](http://underscorejs.org))
  - [Bacon.js](https://baconjs.github.io/) - functional reactive programming library
  - Need an in-memory database for your vis prototype? - try [datavore](https://github.com/StanfordHCI/datavore) or [crossfilter](http://square.github.io/crossfilter/)

- Syntax alternatives: __TypeScript__, CoffeeScript
  - TypeScript is worth considering especially for larger projects since you can leverage static analysis of types to avoid more bugs. 

- Build tools - a few options:
  - Simply use npm script (See [Vega](http://www.github.com/vega/vega) / [Datalib]](http://www.github.com/vega/datalib).)
  - Use [Gulp](http://gulpjs.com/), a a streaming build system 
  - Grunt, which is a config-based build system. (Gulp is easier though) 

- Javascript Frameworks - here are a few popular ones:
  - Backbone.js - Simple MVC Backbone
    - [Backbone Fundamentals](http://addyosmani.github.io/backbone-fundamentals/)
  - Angular.js - better but takes more time to learn (say 1-2 weeks to really understand concepts)
    - Start with [egghead.io](http://egghead.io) and [thinkster.io](http://thinkster.io).  
    - Angular's official document is a pain.  When you look at it, make sure to look at comments so you learn from others' confusion.  Hopefully the community is big, so it should get better overtime though.
    - Use [yeoman](yeoman.io)
    - Useful stuff from mg-newsletter
      - [Angular for jQuery developer](http://www.ng-newsletter.com/posts/angular-for-the-jquery-developer.html?utm_source=ng-newsletter&utm_campaign=5e1542e9ab-AngularJS_Newsletter_11_19_1311_18_2013&utm_medium=email&utm_term=0_fa61364f13-5e1542e9ab-93794813)
    - Make sure to have AngularJS Batarang in Chrome so you can debug *scope*.
  - React.js


### d3.js

- [**Interactive Data Visualization for the Web**](http://chimera.labs.oreilly.com/books/1230000000345) *Scott Murray* ([free online version](http://chimera.labs.oreilly.com/books/1230000000345/index.html))
  - [Scott Murray’s Original tutorial](http://alignedleft.com/tutorials/d3/) (shorter)

- [Vadim's Intro Slides](http://vogievetsky.github.io/IntroD3/#1)
- Jérôme Cukier & Scott Murray’s [d3 tutorial at Strata 2013](https://github.com/alignedleft/strata-d3-tutorial) ([slides](https://github.com/alignedleft/strata-d3-tutorial/raw/master/Strata%202013%20Slides.pdf))
  - (older) [d3 tutorial at Visweek 2012](http://jeromecukier.net/presentations/d3-tutorial/) by Jérôme Cukier, Jeff Heer, and Scott Murray.  ([source](http://jeromecukier.net/d3-tutorial.zip), [demo](http://vis.stanford.edu/jheer/talks/VisWeek2012), [cheatsheet](http://bit.ly/d3cheatsheet))

- More extensive list of examples can be found in [d3's tutorial page](https://github.com/mbostock/d3/wiki/Tutorials) and [Christophe Viau's gallery](http://christopheviau.com/d3list/gallery.html).

### Editor
- Beginner? Start with:
  - [Sublime Text](http://sublimetext.com) with [Emmet](http://emmet.io) and SublimeLinter/JSHint 
  - [Atom](http://atom.io)
- Like IDE and willing to pay? [Webstorm](http://www.jetbrains.com/webstorm/) is a good option.
- [Dash](kapeli.com/dash) for quick documentation look up.