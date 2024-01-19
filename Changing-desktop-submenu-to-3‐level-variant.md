By default, the desktop submenu is a popup that displays all submenu levels in one view:

![image](https://github.com/SnowdogApps/magento2-menu/assets/49198312/6ccc90fe-1b17-446f-8708-e1bb2e261af0)

There is an alternative version "3-level":

![image](https://github.com/SnowdogApps/magento2-menu/assets/49198312/8cca59a3-c29b-4096-8ff4-388b5863bc6f)

* Level 1 opens the submenu popup.
* Level 2 is in the popup on the left.
* Level 3 is displayed in the popup on the right, based on the active level 2 node.

## Examples

To see an example you can:
* Check "Men" submenu on https://menu-hyva.snowdog.dev/.
* Import menu located in `imports/hyva-topmenu-desktop.yaml` and check "Training" submenu ([import instructions](https://github.com/SnowdogApps/magento2-menu/wiki/Importing,-exporting-and-duplicating-menus#import-and-export)).

## Usage

To use a 3-level submenu, you need to change "Submenu template" to "3-Level" in menu node settings in admin for all nodes that are a part of such submenu: 

![Screenshot 2024-01-17 at 11 57 56](https://github.com/SnowdogApps/magento2-menu/assets/49198312/a5645bb7-ef5f-437e-8274-b1fd7ac6b036)


If you want to have a 3-level submenu as default in your project, copy the content of `view/frontend/templates/hyva-topmenu-desktop/menu/custom/sub_menu/3-level.phtml` to `<your-theme-path>/Snowdog_Menu/templates/hyva-topmenu-desktop/menu/sub_menu.phtml`. This way you won't need to change "Submenu template" settings in admin.