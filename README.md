

#Bookfinder

A simple React application that allows users to search for books by title using the [OpenLibrary API](https://openlibrary.org/developers/api).

=> initially we taken the users data from input (where it stored in setInfo state) and i attached it to end the above API.

=> where we fetch the data from the above API by using fetch and stores it in setDATAS state. 

=> after saving the data in DATAS.we map the all datas data and retrieved 
the specified items from the retrieved data.
---

##  Features
-  Search books by title.  
-  Displays:
  - Title  
  - Author(s)  
  - First publish year  
  - Available languages  
-  Live API integration with OpenLibrary.  
- Styled using CSS modules.  

---

##  Tech Stack
- *React* (with functional components and hooks)  
- *CSS Modules* for styling  
- *OpenLibrary API* for fetching book data  

=>Usage

Type a book title in the search bar.

Press Enter or click the Search button.

View results including title, author, publish year, and language.


#THE RETRIEVED LOOKS LIKE BELOW DATA#
{Title: Harry Potter and the Philosopher's Stone
Author: J.K. Rowling
Year: 1997
Language: eng}