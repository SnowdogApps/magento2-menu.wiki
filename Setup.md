## Composer installation
Run the following composer command:
```
composer require snowdog/module-menu
```

### Setup the module

Run the following magento command:

```
bin/magento setup:upgrade
```

## Important note about styling
We don't provide CSS for menu templates. You can either add custom CSS os use themes, or extensions built on top of this module:
- [Hyvä Themes](https://gitlab.hyva.io/hyva-themes/hyva-compat/magento2-snowdog-menu)
- [Snowdog Alpaca theme](https://github.com/SnowdogApps/magento2-alpaca-theme)
- [RedChamps Luma theme support](https://github.com/redchamps/snowdog-menu-luma-support)
- [Victor Seager's Luma theme support](https://github.com/vseager/magento2-snowdog-menu-luma)

## Creating menu and displating it on frontend 
1. Create a new menu in the admin area `Content > Elements > Menus`.
2. Add the created menu to a layout (for example: `Magento_Theme/layout/default.xml`):
  ```xml
  <block
      name="block-name"
      class="Snowdog\Menu\Block\Menu"
  >
      <arguments>
          <argument name="menu" xsi:type="string">
              menu-id
          </argument>
      </arguments>
  </block>
  ```
  * Position it inside another block (parent).
  * Replace:
    * `block-name` with a descriptive name
    * `menu-id` with the `id` of the menu.

3. Render the menu inside the parent block template:
```php
<?= $block->getChildHtml('block-name') ?>
```