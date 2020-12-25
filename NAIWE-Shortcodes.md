## NAIWE Shortcodes

1. `[naiwelink]` - insert a link to the SELZE page with special encoded key to allow MEMBER DISCOUNTS (appears for members only)
1. `[naiwediscount code="discountcode" discount="amount"]` - insert a special reminder for EVENTBRITE discount codes (appears for members only). You can specify `code="discountcode"` with any EVENTBRITE code and discount="amount". Results in a message saying `[Members pay (amount) with discount code (discountcode)]`
1. `[membersonly text="members only text goes here"]` - Inserts the `text` but only if the person is logged in as a MEMBER

## Adding new shortcodes

NAIWE Short Codes are defined in the file 

`/wp-content/naiwe_shortcodes.php`

Here's a sample:

```php
function naiwediscount( $atts = array()) {
 // set up default parameters
    extract(shortcode_atts(array(
     'discount' => '$10',
     'code' => 'NAIWEMEMBER'
    ), $atts));
if ( is_user_logged_in() ) {
	return " (Members pay $discount with discount code $code)";
} else {
//	return 'Welcome, visitor!';
};
```

If you add a new shortcode, be sure to update this file:
`/wp-content/themes/naiwe/functions.php`

with the `add_shortcode()` method

```php
add_shortcode( 'naiwelink', 'naiwelink' );
add_shortcode( 'naiwediscount', 'naiwediscount' );
add_shortcode( 'membersonly', 'membersonly' );
```