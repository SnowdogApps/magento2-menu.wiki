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

## Menu setup for Hyvä

**Demo:** [menu-hyva.snowdog.dev](https://menu-hyva.snowdog.dev/)

### Requirements

* Snowdog Menu version `2.24.0` or later
* Hyvä Theme version `1.3.0` or later

### We provide 3 ready to use menus
* Top menu mobile
* Top menu desktop
* Footer

### To display menus on frontend
You need to create them in admin. There are 2 ways to do this:
1. [Import menus](Importing,-exporting-and-duplicating-menus) located in `imports` directory, then adjust them to your needs. The menus were created using Magento Sample Data.
2. [Create new menus](Creating-a-menu) with `identifier`:
    1. `hyva-topmenu-desktop`
    2. `hyva-topmenu-mobile`
    3. `hyva-menu-footer`

## Menu setup for standard Magento

### Important note about styling
We don't provide CSS for menu templates for standard Magento. You can either add custom CSS or use themes, or extensions built on top of this module:
- [RedChamps Luma theme support](https://github.com/redchamps/snowdog-menu-luma-support)
- [Victor Seager's Luma theme support](https://github.com/vseager/magento2-snowdog-menu-luma)
- [Snowdog Alpaca theme](https://github.com/SnowdogApps/magento2-alpaca-theme)

### To display a menu on frontend
1. [Create a new menu](Creating-a-menu)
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
  * Replace:
    * `block-name` with a descriptive name
    * `menu-id` with the identifier of the menu.
  * Position the block inside another block (parent).

3. Render the menu inside the parent block template:
```php
<?= $block->getChildHtml('block-name') ?>
```