# Overview

This program is going to feature a text based menu-driven UI.  This design will likely change as this project is elaborated, in which case I'll return to update this design.

I realize that some of these sub-menus look much the same.  This is not a mistake.  Whether Sofia is adding a book, searching for a book, editing a book, or printing a report of her books, these fields and categories are used.

# Menu Tiers

The menus are in tiers.  To get to a sub-menu, Sofia goes through one of the higher menus.

For example, to edit a book, Sofia will first search for the book and then choose the edit option.  Likewise for deleting a book.

```
Main Menu
   Add Book
   Search Book
   Report Books

Search Books
   Edit Book
   Delete Book
```

# Structure


```
**Main Menu**
   [A]dd Book
   [S]earch Book
   [R]eport Books
   [Q]uit

**First Tier**
Add Book
   Field: Title
   Field: Author
   Field: Genre
   Field: Rating (1-5)
   Field: Location
   Selection Menu: Category
      Wants
      Owns
      Selling
      Sold
   ==========================
   [S]ave Book and return to main menu
   [D]iscard Changes and return to main menu

Search Book
   Field: Title
   Field: Author
   Field: Genre
   Field: Rating (1-5)
   Field: Location
   Selection Menu: Category
      Wants
      Owns
      Selling
      Sold
   ==========================
   [E]dit Book
   [D]elete Book
   [M]ain Menu

Report Book
   Field: Title
   Field: Author
   Field: Genre
   Field: Rating (1-5)
   Field: Location
   Selection Menu: Category
      Wants
      Owns
      Selling
      Sold
   ==========================
   [P]rint Report
   [M]ain Menu

**Second Tier**
Edit Book
   Field: Title
   Field: Author
   Field: Genre
   Field: Rating (1-5)
   Field: Location
   Selection Menu: Category
      Wants
      Owns
      Selling
      Sold
   ==========================
   [S]ave Book
   [D]iscard Changes
   [M]ain Menu

```