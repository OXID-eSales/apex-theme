# Change Log for OXID APEX Theme

## v3.3.0 - Unreleased

### Fixed
- Remove button is no longer offered for bonus (bundle) products in the basket, as the shop recreates them anyway. The notice list button is hidden for them as well when the basket notice list button setting is set to "Move Product to Noticelist (delete from Basket)" [#0007061](https://bugs.oxid-esales.com/view.php?id=7061)

### Deprecated
- Theme setting `blShowFinalStep` and Google Trusted Stores theme settings (`blUseGoogleTS`, `sGoogleVendorId`, `sGoogleShoppingAccountId`, `sShoppingCountry`, `sShoppingLanguage`, `sPageLanguage`, `sDeliveryDaysOnStock`, `sDeliveryDaysNotOnStock`, `sShippingDaysOnStock`, `sShippingDaysNotOnStock`)

## v3.2.0 - 2026-10-06

### Added
- New blocks wrapping the hidden form parameters in GET forms:
  - `tpl/widget/header/search.html.twig`
    - `widget_header_search_form_hidden_params`
  - `tpl/widget/locator/attributes.html.twig`
    - `widget_locator_attributes_filterlist_hidden_params`
    - `widget_locator_attributes_resetfilter_hidden_params`

### Changed
- Theme assets are built with Vite 7 and Sass 1.80 now, so the asset build requires Node 20.19 or newer
- Bootstrap is imported in `build/scss/style.scss` through bare package specifiers instead of relative paths
- Deprecated Sass syntax replaced in the theme styles

### Removed
- Unused `dart-sass` and `matchdep` dev dependencies
- PayPal module styles from the theme so the PayPal module's own styles are no longer overridden (fixes minibasket Express Checkout button position)
- non-functional Twig block hooks from `tabs.html.twig`: 
  - `details_tabs_longdescription`
  - `details_tabs_attributes`
  - `details_tabs_tags`
  - `details_tabs_media`
  - `details_tabs_comments`
  - `details_tabs_invite`
- Twig block hooks from `related_products_tabs.html.twig`: 
  - `details_relatedproducts_accessoires`
  - `details_relatedproducts_also_bought`
  - `details_relatedproducts_similarproducts`
  - `details_relatedproducts_crossselling`

### Fixed
- Value of article external URL is now escaped and only rendered for `http://` and `https://` URLs
- Order history showing "Shipped" status for unshipped orders due to stale empty-date sentinel [PR-72](https://github.com/OXID-eSales/apex-theme/pull/72)
- Price calculation in order summary e-mails [#0007880](https://bugs.oxid-esales.com/view.php?id=7880)
- Tabs on product detail page not rendering content when using `tabs.html.twig` or `related_products_tabs.html.twig`[#0007703](https://bugs.oxid-esales.com/view.php?id=7703)
- Missing template `tpl/widget/product/action.html.twig` for the `oxwactions` widget [#0007866](https://bugs.oxid-esales.com/view.php?id=7866)
- Recommendation list page (`cl=recommlist`) not rendering due to leftover Smarty `->` syntax in the template; heading title, author and search term are now properly escaped [#0008006](https://bugs.oxid-esales.com/view.php?id=8006)
- Review page (`cl=review`) and recommendation list page (`cl=recommlist`) not rendering when reviews are enabled

## v3.1.0 - 2026-04-08

### Added
- Sanitize HTML filter for content
- New block `agb_checkbox` in `tpl/page/checkout/inc/agb.html.twig` for easier customization by payment modules [PR-69](https://github.com/OXID-eSales/apex-theme/pull/69)

### Changed
- Removed Bootstrap 3 CSS classes from templates
- Removed usage of BaseController::getViewParameter()
- listitem_grid.html.twig: Wishlist link converted to POST form
- summary_sidebar.html.twig: Voucher removal converted to POST form
- movetonoticelist.js: AJAX request converted to POST

### Fixed
- Product gallery and grid listing images now respect the `blConvertImagesToWebP` setting
- Product grid listing hover image no longer broken on mobile viewports
- Category dropdown no longer shown when all subcategories are hidden [#0007178](https://bugs.oxid-esales.com/view.php?id=7178)

## v3.0.2- 2025-11-10

### Fixed
- Min order price display showing double formatted price by changing from deprecated oView.getMinOrderPrice() to oxcmp_basket.getMinOrderPrice()

## v3.0.1 - 2025-10-15

### Changed
- Upgrade vite version

## v3.0.0 - 2025-10-14

### Added
- Added password, Billing/shipping and newsletter settings section to my account dashboard
- New blocks:
  - `tpl/page/checkout//minibasket.html.twig`
    - widget_minibasket_loworderprice_top
  - `tpl/page/checkout/order.html.twig`
    - widget_minibasket_loworderprice_top
  - `tpl/page/checkout/payment.html.twig`
    - widget_minibasket_loworderprice_top
  - `tpl/page/checkout/user.html.twig`
    - checkout_user_errors
    - widget_minibasket_loworderprice_top
  - New template block `analytics_scripts`  in tpl/layout/base.html.twig for injecting analytics and dynamic scripts.

### Deprecated
- The `morecategories` template is deprecated and will be removed in the next major version

### Fixed
- Product selection in basket overview page [#0007708](https://bugs.oxid-esales.com/view.php?id=7708)
- Product selection for line type view in listing page
- Addressed an issue where using the browser's back button did not return the customer to previous step during checkout [#0007004](https://bugs.oxid-esales.com/view.php?id=7004)
- Clear inputs and adjust contact form success message design on submit [#0006031](https://bugs.oxid-esales.com/view.php?id=6031)
- Display minimum order message on every checkout step [#0007637](https://bugs.oxid-esales.com/view.php?id=7637)
- Explanation marks for downloadable products [#0006917](https://bugs.oxid-esales.com/view.php?id=6917)
- Empty language keys but used in templates [#0005701](https://bugs.oxid-esales.com/view.php?id=5701)

### Changed
- Removed Grunt entirely and migrated all build tasks to Vite
- Removed whitespace from the salutation field's default value in the subscription form
