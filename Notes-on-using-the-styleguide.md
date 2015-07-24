On this page I will write down notes on the _user experience_ on creating a [web viewer](http://cartodb.github.io/labs-carbontool2/) using the styleguide.

* The tooltip appears displaced on the sidebar

  ```html
<button class="button button--small button--gray">
  <a class="btn btn-sm btn-success draw">
    <span class="Tooltip Tooltip--horizontal-left Tooltip--vertical-bottom">
      Select an area to analyse
    </span>
    Launch 
  </a>
</button>
```

* I added a `button--gray` class to create a _disabled_ button

* I'd need a full layout example because the grid>gridinner>gridcell hierarchy I'm using is adding 40 pixels to the width of the page and I don't know how to set up the typical vertical set up of "header + content filling vspace + footer"

* It asumes there's a font folder aside of the scripts folder with the `cartoIconNew.ttf` and `cartoIconNew.woff` files.


