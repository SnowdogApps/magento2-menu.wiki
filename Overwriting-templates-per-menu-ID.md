You have to add new folder with menu ID and add same structure like in default folder. 

For example, to overwrite templates of menu with ID `menu_main` the folders structure should look like this:
```
Snowdog_Menu
  └─ templates
    └─ menu_main
      │- menu
      │  │- node_type
      │  │  │- category.phtml
      │  │  └─ ...
      │  └─ sub_menu.phtml
      └─ menu.phtml
```