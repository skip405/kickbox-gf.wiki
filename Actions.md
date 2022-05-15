## kickbox_gf_init

Action `kickbox_gf_init` fires when Gravity Forms Kickbox Add-On has been initialized.

## kickbox_gf_cached_verification

Action `kickbox_gf_cached_verification` fires when a verification got retrieved from the Database as a cached one. Provides access to `$email` and `$cached_verification`.

**Example**:

```
add_action( 'kickbox_gf_cached_verification', 'my_func', 10, 2 );

function my_func( $email, $cached_verification ) {
    // use $email or $cached_verification somehow
}
```

## kickbox_gf_verification_interpreted

Action `kickbox_gf_verification_interpreted` fires when a verification got interpreted in accordance with the specified configuration settings. Provides access to `$verification` and `$interpretation`. **NB**: Fires for invalid verifications too, e.g. when Kickbox responds with the `Insufficient balance` error or HTTP-request fails.

**Example**:

```
add_action( 'kickbox_gf_verification_interpreted', 'my_func', 10, 2 );

function my_func( $verification, $interpretation ) {
    // use $verificationor $interpretation somehow
}
```

## kickbox_gf_verifications_before_pruning

Action `kickbox_gf_verifications_before_pruning` fires when the CRON-job responsible for pruning cached verifications received stored ones from the database.

## kickbox_gf_verifications_pruned

Action `kickbox_gf_verifications_pruned` fires when the CRON-job responsible for pruning cached verifications has put the pruned ones to the database.