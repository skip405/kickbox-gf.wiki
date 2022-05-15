## kickbox_gf_init

Action `kickbox_gf_init` fires when Gravity Forms Kickbox Add-On has been initialized.

## kickbox_gf_cached_verification

Action `kickbox_gf_cached_verification` fires when a verification got retrieved from the Database as a cached one. Provides access to `$email` and `$cached_verification`.

Example:

```
add_action( 'kickbox_gf_cached_verification', 'my_func', 10, 2 );

function my_func( $email, $cached_verification ) {
    // use $email or $cached_verification somehow
}
```