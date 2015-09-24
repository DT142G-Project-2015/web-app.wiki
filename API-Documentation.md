# API Documentation

Preliminary API docs for the JSON based REST API.


### Item Resource

    /api/item                     GET      Get all items.
    /api/item?excludeMenuId=X     GET      Get all items not on the menu with id = X
    /api/item                     POST     Create a new item from POST JSON formatted data. See (1)
    /api/item/X                   GET      Get item with id = X
    /api/item/X                   DELETE   Delete item with id = X
    /api/item/X                   PUT      Update item with id = X (NOT IMPLEMENTED)


**(1)** Format of JSON POST request for creating a new item:

    {
        "name": "Kaka",
        "description": "god",
        "price": 15
    }
 

### Menu Resource

    /api/menu                     GET      Get all menus.
    /api/menu/X                   GET      Get menu with id = X
    /api/menu/X                   *        NOT IMPLEMENTED

### Menu / Item Resource

    /api/menu/X/item              GET      Gets all items on this menu (id = X).
    /api/menu/X/item              POST     Adds an item as a menu item. See (2)
    /api/menu/X/item/Y            DELETE   Removes menu item (id = Y) from this menu.

**(2)** Format of JSON POST request for adding a item from the Item Resource to a Menu

    {
        "item_id": 3
    }


