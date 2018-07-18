To avoid the following warning: 

```
Deprecated: Automatically populating $HTTP_RAW_POST_DATA is deprecated and will be removed in a future version. To avoid this warning set 'always_populate_raw_post_data' to '-1' in php.ini and use the php://input stream instead. 
```
Change always_populate_raw_post_data INI setting to accept three values instead of two.
- `-1`: The behavior of master; don't ever populate $GLOBALS[HTTP_RAW_POST_DATA]
- `0/off/whatever`: BC behavior (populate if content-type is not registered or request method is other than POST)
- `1/on/yes/true`: BC behavior (always populate $GLOBALS[HTTP_RAW_POST_DATA])

So, setting it to -1 not only avoids the warning, like the message said, but it also finally disables populating this variable, which is what needed to a void the warning.

```ini
always_populate_raw_post_data = -1
```