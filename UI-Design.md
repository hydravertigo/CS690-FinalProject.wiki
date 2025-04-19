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

To print report: Copy and paste the above report into a text editor, then press CTRL-P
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
# Search Book

This option lets the user enter a book title to search for.  If the title is found, the info is displayed about it.  If the title is not found, an error message is displayed.  In both cases the program then returns to the main menu.

## A book not in the database
```
Search Title: Vanity Fair
┌────────────────────────────────────────────────┐
│ The title "Vanity Fair" is not in the database │
└────────────────────────────────────────────────┘
```
## A book that is in the database
```
Search Title: Dracula
┌─────────┬─────────────┬────────┬────────┬─────────┬──────────┐
│ Title   │ Author      │ Genre  │ Rating │ State   │ Location │
├─────────┼─────────────┼────────┼────────┼─────────┼──────────┤
│ Dracula │ Bram Stoker │ Horror │ 5      │ Selling │ Shelf    │
└─────────┴─────────────┴────────┴────────┴─────────┴──────────┘
```
# Update Book

The update book option asks the user to enter a title. If that title is found, then the current info for that book is presented to the user.  Then the user is given the opportunity to edit each field within the book's record, with the exception of the title.  For each field, if the user simply presses enter, then the existing information is used.  If the user enters new information at the prompt, then the field is updated with that information.  After all info has been entered, the database is updated and the new book information is presented to the user.  Then the program returns to the main menu.

If the book is not in the database then an error message is displayed and the program returns to the main menu.

## A book in the database

```
Update Title: Oliver Twist
┌──────────────┬─────────────────┬───────┬────────┬───────┬──────────┐
│ Title        │ Author          │ Genre │ Rating │ State │ Location │
├──────────────┼─────────────────┼───────┼────────┼───────┼──────────┤
│ Oliver Twist │ Charles Dickens │ Drama │ 4      │ Wants │ Store    │
└──────────────┴─────────────────┴───────┴────────┴───────┴──────────┘

Enter Update Information, press enter to keep current value:
Author : (Charles Dickens) : David Letterman

Enter Update Information, press enter to keep current value:
Genre : (Drama) :

Enter Update Information, press enter to keep current value:
Rating : (4) :

Please select state:

> Keep Current State : (Wants)
  Owns
  Wants
  Selling
  Sold

Enter Update Information, press enter to keep current value:
Location : (Store) :
┌──────────────┬─────────────────┬───────┬────────┬───────┬──────────┐
│ Title        │ Author          │ Genre │ Rating │ State │ Location │
├──────────────┼─────────────────┼───────┼────────┼───────┼──────────┤
│ Oliver Twist │ David Letterman │ Drama │ 4      │ Wants │ Store    │
└──────────────┴─────────────────┴───────┴────────┴───────┴──────────┘
```

## A book not in the database
```
Update Title: Vanity Fair
┌────────────────────────────────────────────────┐
│ The title "Vanity Fair" is not in the database │
└────────────────────────────────────────────────┘
```
# Remove Book

The user is asked for the title of the book.  If the book is in the database, then it is removed.  If the book is not in the database, then an error message is presented.  In both cases the program then returns to the main menu

## A book in the database

```
Remove Title: Huckleberry Finn
┌──────────────────┬────────────┬─────────┬────────┬───────┬──────────┐
│ Title            │ Author     │ Genre   │ Rating │ State │ Location │
├──────────────────┼────────────┼─────────┼────────┼───────┼──────────┤
│ Huckleberry Finn │ Mark Twain │ Fiction │ 5      │ Owns  │ Table    │
└──────────────────┴────────────┴─────────┴────────┴───────┴──────────┘
Status: Removed
```

## A book not in the database
```
Remove Title: Vanity Fair
┌────────────────────────────────────────────────┐
│ The title "Vanity Fair" is not in the database │
└────────────────────────────────────────────────┘
```

# Count Books

This option simply returns a count of how many books are in the database then returns to the main menu
```
There are 5 books in the database
```
# Report Books

This option opens up a sub-menu which allows the user to select the type of report to be generated

```
Please select option:

> All Books
  Author
  Genre
  Rating
  Location
  State
```
## All Books

This option prints all of the books in the database and is equivalent to the `List All Books` option in the main menu.  After printing the full list of books the, program will return to the main menu

```

┌─────────────────────┬────────────────────────┬───────────┬────────┬─────────┬──────────┐
│ Title               │ Author                 │ Genre     │ Rating │ State   │ Location │
├─────────────────────┼────────────────────────┼───────────┼────────┼─────────┼──────────┤
│ Alice in Wonderland │ Lewis Carrol           │ Fantasy   │ 5      │ Owns    │ Shelf    │
│ Treasure Island     │ Robert Lewis Stevenson │ Adventure │ 5      │ Owns    │ Shelf    │
│ Dracula             │ Bram Stoker            │ Horror    │ 5      │ Selling │ Shelf    │
│ Moby Dick           │ Herman Melville        │ Drama     │ 1      │ Owns    │ Shelf    │
│ Oliver Twist        │ David Letterman        │ Drama     │ 4      │ Wants   │ Store    │
└─────────────────────┴────────────────────────┴───────────┴────────┴─────────┴──────────┘
There are 5 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```

## Author

This option allows the user to generate a list of all books by a particular author:

### For an author in the database:
```
Please enter a search value: Lewis Carrol
┌─────────────────────┬──────────────┬─────────┬────────┬───────┬──────────┐
│ Title               │ Author       │ Genre   │ Rating │ State │ Location │
├─────────────────────┼──────────────┼─────────┼────────┼───────┼──────────┤
│ Alice in Wonderland │ Lewis Carrol │ Fantasy │ 5      │ Owns  │ Shelf    │
└─────────────────────┴──────────────┴─────────┴────────┴───────┴──────────┘
There are 1 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```
### For an author not in the database
```
Please enter a search value: Bob Dylan
┌────────────────────────────┐
│ This report has no entries │
└────────────────────────────┘
There are 0 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```

## Genre

This option allows the user to print all of the books in a particular genre

### When the genre is in the database

```
Please enter a search value: Drama
┌──────────────┬─────────────────┬───────┬────────┬───────┬──────────┐
│ Title        │ Author          │ Genre │ Rating │ State │ Location │
├──────────────┼─────────────────┼───────┼────────┼───────┼──────────┤
│ Moby Dick    │ Herman Melville │ Drama │ 1      │ Owns  │ Shelf    │
│ Oliver Twist │ David Letterman │ Drama │ 4      │ Wants │ Store    │
└──────────────┴─────────────────┴───────┴────────┴───────┴──────────┘
There are 2 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```

### When the genre is not in the database

```
Please enter a search value: Non-Fiction
┌────────────────────────────┐
│ This report has no entries │
└────────────────────────────┘
There are 0 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```

## Rating

This option allows the user to select books with a particular rating (1-5):

### When the rating exists in the database

```
Please enter a search value: 5
┌─────────────────────┬────────────────────────┬───────────┬────────┬─────────┬──────────┐
│ Title               │ Author                 │ Genre     │ Rating │ State   │ Location │
├─────────────────────┼────────────────────────┼───────────┼────────┼─────────┼──────────┤
│ Alice in Wonderland │ Lewis Carrol           │ Fantasy   │ 5      │ Owns    │ Shelf    │
│ Treasure Island     │ Robert Lewis Stevenson │ Adventure │ 5      │ Owns    │ Shelf    │
│ Dracula             │ Bram Stoker            │ Horror    │ 5      │ Selling │ Shelf    │
└─────────────────────┴────────────────────────┴───────────┴────────┴─────────┴──────────┘
There are 3 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```

### When the rating does not exist in the database:
```
Please enter a search value: 2
┌────────────────────────────┐
│ This report has no entries │
└────────────────────────────┘
There are 0 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```

## Location

This option lets the user search for books in a free-form location:

### When the location is in the database
```
Please enter a search value: Shelf
┌─────────────────────┬────────────────────────┬───────────┬────────┬─────────┬──────────┐
│ Title               │ Author                 │ Genre     │ Rating │ State   │ Location │
├─────────────────────┼────────────────────────┼───────────┼────────┼─────────┼──────────┤
│ Alice in Wonderland │ Lewis Carrol           │ Fantasy   │ 5      │ Owns    │ Shelf    │
│ Treasure Island     │ Robert Lewis Stevenson │ Adventure │ 5      │ Owns    │ Shelf    │
│ Dracula             │ Bram Stoker            │ Horror    │ 5      │ Selling │ Shelf    │
│ Moby Dick           │ Herman Melville        │ Drama     │ 1      │ Owns    │ Shelf    │
└─────────────────────┴────────────────────────┴───────────┴────────┴─────────┴──────────┘
There are 4 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```

### When the location is not in the database

```
Please enter a search value: Bookcase
┌────────────────────────────┐
│ This report has no entries │
└────────────────────────────┘
There are 0 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```

## State

This option presents a menu with the four possible book states, then presents a report of all the books in that state

### Example of a state with books present

```

> Owns
  Wants
  Selling
  Sold

┌─────────────────────┬────────────────────────┬───────────┬────────┬───────┬──────────┐
│ Title               │ Author                 │ Genre     │ Rating │ State │ Location │
├─────────────────────┼────────────────────────┼───────────┼────────┼───────┼──────────┤
│ Alice in Wonderland │ Lewis Carrol           │ Fantasy   │ 5      │ Owns  │ Shelf    │
│ Treasure Island     │ Robert Lewis Stevenson │ Adventure │ 5      │ Owns  │ Shelf    │
│ Moby Dick           │ Herman Melville        │ Drama     │ 1      │ Owns  │ Shelf    │
└─────────────────────┴────────────────────────┴───────────┴────────┴───────┴──────────┘
There are 3 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```

### Example of a state that has no books

```
  Owns
  Wants
  Selling
> Sold

┌────────────────────────────┐
│ This report has no entries │
└────────────────────────────┘
There are 0 books in this report

To print report: Copy and paste the above report into a text editor, then press CTRL-P
```

# Exit Program

This option exits the program.
