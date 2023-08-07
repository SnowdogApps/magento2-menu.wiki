## 1. In admin click CONTENT -> Menus -> Create new menu

![Screenshot 2023-08-07 at 15 59 07](https://github.com/SnowdogApps/magento2-menu/assets/49198312/6e381b25-a89b-4a4d-acff-c613c2edbf0a)
![Screenshot 2023-08-07 at 16 04 42](https://github.com/SnowdogApps/magento2-menu/assets/49198312/d8177c83-9684-47f8-ae67-188dba99346b)

## 2. Input main information
* **Enable menu:** This controls whether or not the menu can appear on frontend. 
* **Menu Title:** Name of your menu for admin purposes.
* **Identifier:** It’s the Unique ID that identifies your menu. This key will be used to reference the menu in theme.
* **Menu Main CSS Class:** This class will be added to the menu wrapper element.
* **Store View:** This is helpful when you have multiple store views for example for different languages and you want to create different menus for each. 

![Screenshot 2023-08-07 at 16 13 54](https://github.com/SnowdogApps/magento2-menu/assets/49198312/fdaee9d7-984a-446e-a164-353d76120e60)

## 3. Set up nodes
Nodes are the building blocks of menu. 

### Node types:
* **Category:** Adds a link to a selected category from your catalog tree.
* **Product:** Adds a link to a product.
* **CMS Page Link:** Adds a link to a selected page from CONTENT -> pages.
* **CMS Blocks:** Adds content of a selected block from CONTENT -> blocks.
* **Custom Url:** Adds a link to any internal or external page. You can select whether or not the page will open in a new browser tab.
* **Wrapper:** Adds a wrapper element without any content. It's useful for grouping nodes together, creating nested menu structures, and styling.

## 4. Click "Save"