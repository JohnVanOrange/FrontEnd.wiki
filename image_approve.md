http://johnvanorange.com/api/image/approve

### Purpose:
Approves an image. If the image was reported, it will resolve all reports. If the image was hidden, it will now be displayed.  Must be logged on as admin to access this method.

### Parameters:
image _(required)_

nsfw _(optional)_

sid _(optional)_

### Values:

image - 6-digit id of the image

nsfw - If an image should be marked as approved, but NSFW, setting this to 'true' or '1' will mark the image that way.

sid - Session ID that is provided when logged in.  This is also set as a cookie. Only required if the cookie sid header is not sent.