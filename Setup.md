## General steps
1. Create a new menu in the admin area `Content > Elements > Menus`.
2. Add a new block to the layout, using the same ID as in the admin area.
```xml
<block name="block-name" class="Snowdog\Menu\Block\Menu">
   <arguments>
      <argument name="menu" xsi:type="string">menu-id</argument>
   </arguments>
</block>
```
3. Use the created block in the template
```php
<?= $block->getChildHtml('block-name') ?>
```


***

## This module doesn't provide styling

You can use themes or extensions built on top of this module if you are looking for something that works out of the box:
- [Hyvä Themes](https://gitlab.hyva.io/hyva-themes/hyva-compat/magento2-snowdog-menu)
- [Snowdog Alpaca theme](https://github.com/SnowdogApps/magento2-alpaca-theme)
- [RedChamps Luma theme support](https://github.com/redchamps/snowdog-menu-luma-support)
- [Victor Seager's Luma theme support](https://github.com/vseager/magento2-snowdog-menu-luma)