# Overview

This program is going to feature a text based menu-driven UI.  I'm using the [Spectre.Console](https://spectreconsole.net/) library to improve the interactivity of the UI.

This design will likely change as this project is elaborated, in which case I'll return to update this design.

# Main Menu

The main menu is presented as a list of options that can be selected with the up and down arrow:

```
Please select option:

> List All Books
  Add Book
  Search Book
  Update Book
  Remove Book
  Count Books
  Report Books
  Exit Program
```
# List All Books

This option will list all of the books in the database then return to the main menu:

```
┌─────────────────────┬────────────────────────┬───────────┬────────┬─────────┬──────────┐
│ Title               │ Author                 │ Genre     │ Rating │ State   │ Location │
├─────────────────────┼────────────────────────┼───────────┼────────┼─────────┼──────────┤
│ Alice in Wonderland │ Lewis Carrol           │ Fantasy   │ 5      │ Owns    │ Shelf    │
│ Treasure Island     │ Robert Lewis Stevenson │ Adventure │ 5      │ Owns    │ Shelf    │
│ Oliver Twist        │ Charles Dickens        │ Drama     │ 4      │ Wants   │ Store    │
│ Dracula             │ Bram Stoker            │ Horror    │ 5      │ Selling │ Shelf    │
│ Moby Dick           │ Herman Melville        │ Drama     │ 1      │ Owns    │ Shelf    │
└─────────────────────┴────────────────────────┴───────────┴────────┴─────────┴──────────┘

There are 5 books in the database
```
# Add Book

This option allows the user to enter the information about a new book.  Most of the fields are text.  The State field is selected from a list.  The new book information is then displayed and the program returns to the main menu

```
Title: Huckleberry Finn
Author: Mark Twain
Genre: Fiction
Rating (1-5): 5
Please Choose State Option:

> Owns
  Wants
  Selling
  Sold

Location: Table
┌──────────────────┬────────────┬─────────┬────────┬───────┬──────────┐
│ Title            │ Author     │ Genre   │ Rating │ State │ Location │
├──────────────────┼────────────┼─────────┼────────┼───────┼──────────┤
│ Huckleberry Finn │ Mark Twain │ Fiction │ 5      │ Owns  │ Table    │
└──────────────────┴────────────┴─────────┴────────┴───────┴──────────┘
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