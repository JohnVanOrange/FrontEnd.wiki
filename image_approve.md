http://johnvanorange.com/api/image/approve

### Purpose:
Approves an image. If the image was reported, it will resolve all reports. If the image was hidden, it will now be displayed.  Must be logged on as admin to access this method.

### Parameters:
image _(required)_

sid _(optional)_

### Values:

image - 6-digit id of the image

sid - Session ID that is provided when logged in.  This is also set as a cookie. Only required if the cookie sid header is not sent.