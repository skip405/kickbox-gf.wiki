## kickbox_gf_verification_priority

Filter `kickbox_gf_verification_priority` allows to change the default verification priority. Defaults to `11`.

**Params**:

| Name | Type | Description |
| --- | --- | --- |
| `$priority` | `int`| WordPress priority for `apply_filters()` |

**Example**:

```
add_filter( 'kickbox_gf_verification_priority', function () {
    return 10;
} );

```

## kickbox_gf_api_key

Filter `kickbox_gf_api_key` allows to specify a Kickbox API key. Defaults to the value set on the plugin settings page.

**Params**:

| Name | Type | Description |
| --- | --- | --- |
| `$api_key` | `string`| Kickbox API key |

**Example**:

```
add_filter( 'kickbox_gf_api_key', function () {
    return 'KICKBOX_API_KEY'; // use a valid Kickbox API key
} );

```

## kickbox_gf_field_name_before_verification

Filter `kickbox_gf_field_name_before_verification` allows to change the field name before getting its value from `$_POST`. Defaults to `"input_{$field['id']}"`.

## kickbox_gf_field_value_before_verification

Filter `kickbox_gf_field_value_before_verification` allows to change the passed field value before verification.

## kickbox_gf_verification

Filter `kickbox_gf_verification` allows to change the verification. **NB**: This filter fires for cached verifications too.

Example:

```
add_filter( 'kickbox_gf_verification', function ( $verification ) {
    return $verification;
} );

```

## kickbox_gf_interpretation

Filter `kickbox_gf_interpretation` allows to change the interpretation. **NB**: This filter fires for failed verifications too.

Example:

```
add_filter( 'kickbox_gf_interpretation', function ( $interpretation ) {
    return $interpretation;
} );

```

## kickbox_gf_ignored_reasons

Filter `kickbox_gf_ignored_reasons` allows to modify the list of Kickbox reasons that should be ignored and interpreted as `valid`. Defaults to `array( "timeout", "unexpected_error" )`.

**Example**:

```
add_filter( 'kickbox_gf_ignored_reasons', function ( $reasons ) {
    return array();
} );

```

## kickbox_gf_configuration

Filter `kickbox_gf_configuration` allows to modify the Kickbox settings to check values against. Defaults to `array( "timeout", "unexpected_error" )`.