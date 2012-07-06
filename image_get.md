http://johnvanorange.com/api/image/get

### Purpose:
Retrieve information about an image.

### Parameters:

image _(required)_

sid _(optional)_

### Values:

image - The 6-digit id, or the filename of the image, with or without the file extension.

sid - Session ID that is provided when logged in.  This is also set as a cookie. Only required if the cookie sid header is not sent and user specific data about the image is desired. (Such as if the image is saved, or has been voted on previously)