Welcome to the handlebars-ex wiki!


## Status


Currently the code is in alpha stage and lot of work is ahead to convert handlebarsX into a really capable parser.
Next the list of handlebars features and grammar feature, and its status:

 - **Handlebars Single evaluations**: SUPPORTED 
```html
<button name="my-button">{{buttonName}}</button>
<a href="{{{data.href}}}">Evaluate without escape</a>
```

  - **Handlebars Evaluations path**: PARTIAL

Notice that in the context of handlebarsX when the referenced path is in a parent context eg. **../** is called *Look Up*. Single look ups as the following DO are supported.
```html
<p>{{../../parentContent}}</p>
```
Current context reference (both by a dot or using the reserved word *this*) are NOT supported. Sample:
```html
<p>{{./currenttContent}}</p>
<p>{{this/currenttContent}}</p>
```
Note: the following case:
```html
<p>{{this.currenttContent}}</p>
```
Is treated as a single evaluation. The fact that the variable used is called this does not affect the parsing process.

  - **Handlebars Comments**: PARTIAL

Only certain kind of comments are valid:
```html
{{!-- Supported comment --}}
{{! NOT SUPPORTED COMMENT }}
```
  - **Handlebars Each iterator**: SUPPORTED
  - **Handlebars If condition**: SUPPORTED
  - **Handlebars Unless condition**: SUPPORTED
  - **Handlebars Partials**: NOT SUPPORTED

I have no plans to support it in the near future

  - **Handlebars With**: NOT SUPPORTED
  - **Handlebars lookup helper**: NOT SUPPORTED

Please notice that in the context of handlebarsX we name as *look up* each time there is a expression in the form: '../../value'

  - **Handlebars log helper**: NOT SUPPORTED
  - **HTML Comments**: SUPPORTED
  - **HTML Void elements**: PARTIAL

The state of the art in this point, is that currently all browser support *div* that does not close, *p* incomplete, and so on. Unfortunately that is not the case of handlebarsX, only the following can be valid as void elements: *area, base, basefont, br, col, command, embed, frame, hr, img, isindex, keygen, link, meta, param, source, track, wbr, path, circle, ellipse, line, rect, use, stop, polyline, polygon*

  - **Use handlebars as attributes name**: NOT SUPPORTED

I hope this case would not be too common, but expression as the following are not supported:

```html
<div {{@first}}="value" > </div>
<div {{expression}}="test" ></div>
<div {{any valid handlebars code here}}="test" ></div>
```