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

### Types of nodes
* **Category:** Adds a link to a selected category from your catalog tree.
* **Product:** Adds a link to a product.
* **CMS Page Link:** Adds a link to a selected page from CONTENT -> pages.
* **CMS Blocks:** Adds content of a selected block from CONTENT -> blocks.
* **Custom Url:** Adds a link to any internal or external page. You can select whether or not the page will open in a new browser tab.
  
  **Tip!** Leave "Custom URL" field empty to add text without a link. 
* **Wrapper:** Adds a wrapper element without any content. It's useful for grouping nodes together, creating nested lists structure, and styling.

### Ways to add nodes
There are multiple ways of adding nodes to menu.
#### 1. Import from Categories
![Screenshot 2023-08-07 at 17 45 54](https://github.com/SnowdogApps/magento2-menu/assets/49198312/5a7614c4-ec4b-4aa3-b24f-5d56db87af3e)
This feature can help you kick-start a new menu based on categories in your catalog tree. It will add categories from your whole catalog or a selected part as nodes to the menu, properly nesting them.

**Warning!** The import will wipe out all your pre-existing nodes in the menu.

#### 2. Use "+" button
![Screenshot 2023-08-07 at 17 53 46](https://github.com/SnowdogApps/magento2-menu/assets/49198312/fe4c9a17-323e-4459-b40f-03bb1b0e77c6)
This will add a node inside the node you clicked. Nodes inside another node create a submenu. 

### Changing nodes' position
You can drag a node and drop it to a different position.

### Editing a node
To edit a  node click the pencil icon. It will display node settings below.
![Screenshot 2023-08-07 at 18 01 27](https://github.com/SnowdogApps/magento2-menu/assets/49198312/dc791de9-9ea0-4299-b250-668332aa7425)

* **Enabled:** Determines whether or not the node will appear in the menu.
* **Node Type:** Sets the type of node to one of the types previously described. 
* **Additional Type Options:** Depend on the type selected above.
* **Templates:** Template selectors are active when there are multiple templates in theme for a specific node type or submenu. By default, there's one template for every node type and submenu so the selectors are disabled. 
## 4. Click "Save"