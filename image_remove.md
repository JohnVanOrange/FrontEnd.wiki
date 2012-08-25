http://johnvanorange.com/api/image/remove

### Purpose:
Removes an image and everything associated with it.  Must be logged on as admin to access this method.

### Parameters:
id _(semi-optional)_

uid _(semi-optional)_

sid _(optional)_

### Values:

id - The numeric ID of an image.  Either this or the uid is required.  Eventually this will be phased out and the uid will be required.

uid - The 6-digit UID of an image.  If this is not given, the id must be. Eventually this will be required.

sid - Session ID that is provided when logged in.  This is also set as a cookie. Only required if the cookie sid header is not sent.