http://johnvanorange.com/api/theme/set

### Purpose:
Set the UI theme

### Parameters:

theme _(required)_

sid _(optional)_

### Values:

theme - Allowed values are "light" or "dark".  If the user is logged in, this setting is associated with their account. Otherwise, this value is stored as a browser cookie.

sid - Session ID that is provided when logged in.  This is also set as a cookie. Only required if the cookie sid header is not sent and it's desired to have this data saved with a user account.