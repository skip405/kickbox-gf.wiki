## kickbox_gf_verification_priority

Filter `kickbox_gf_verification_priority` can be used to change the default verification priority. Defaults to `11`.

Example:

```
add_filter( 'kickbox_gf_verification_priority', function () {
    return 10;
} );

```