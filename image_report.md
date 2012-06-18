http://johnvanorange.com/api/image/report

### Purpose:
Allows reporting of problematic images so they may undergo review.

### Parameters:

id _(required)_

type _(required)_

reason _(optional)_

### Values:

id - Currently the images numeric ID. Eventually will be changed to the 6-digit id.

type - Number value representing the reason type.  There will eventually be an API call to list the reason types.

reason - Free text that gives an explanation to the report.  This is optional and not currently implemented in the site's UI.