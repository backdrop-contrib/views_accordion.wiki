Welcome to the views_accordion wiki!

## Configuration and Usage

Your view must meet the following requirements:
  * ``Format`` = ``Views Accordion`` in the Style dialog within your view.
  * Review the Format settings.
  * ``Show`` = ``Fields`` as the row style, under the Format setting.
  * Provide at least two fields to display (Example: ``Title and Body`` or ``Question and Answer``).

**Important Note:**
The first field WILL be used as the header for each accordion section, all
others will be displayed when the header is clicked. The module creates an
accordion section per row of results from the view. If the first field includes
a link, this link will not function (the `js` will return false). Nothing will
break but you should be aware that this will happen.
