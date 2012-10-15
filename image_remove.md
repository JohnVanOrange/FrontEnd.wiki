http://johnvanorange.com/api/image/remove

### Purpose:
Removes an image and everything associated with it.  Must be logged on as admin to access this method.

### Parameters:

image _(required)_

sid _(optional)_

### Values:

image - The 6-digit UID of an image.

sid - Session ID that is provided when logged in.  This is also set as a cookie. Only required if the cookie sid header is not sent.