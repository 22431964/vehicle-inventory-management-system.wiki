**Algorithms used:**
The Vehicle Inventory Management System uses searching and sorting algorithms to manage vehicle records efficiently.
Linear Search:
Linear search checks vehicle records one at a time until the required vehicle is found.
Purpose: To search through vehicle records.
Best-case time complexity: O(1).
Average and worst-case time complexity: O(n).
It is simple to implement and works without requiring the records to be sorted.
Merge Sort:
Merge sort divides a collection into smaller sections, sorts each section and combines them into an ordered collection.
Purpose: To sort vehicles by price or mileage.
Best-case time complexity: O(n log n).
Average-case time complexity: O(n log n).
Worst-case time complexity: O(n log n).
Additional space complexity: O(n).
Merge sort was selected because it provides efficient and consistent sorting performance.

**Data Structures Used:**
Custom Hash Table:
A custom hash table stores vehicle records using their registration numbers as keys.
Average-case search: O(1).
Average-case insertion: O(1).
Average-case deletion: O(1).
Worst-case operations: O(n).
The hash table uses a hashing process to determine where a vehicle record should be stored. It also handles collisions, which happen when different keys produce the same location.

Python Lists:
Lists are used to hold and process collections of vehicle records.
Access by index: O(1).
Searching an unsorted list: O(n).
Appending an item: O(1) amortised.
Lists are useful for processing records during searching, sorting and displaying vehicle information.

Big O Complexity Summary:
linear search O(n)
merge sort O(n log n)
Hash Table Search O(1)
Hash Table Insertion O(1)
Hash Table deletion O(1)
Python list access by Index O(1)

Why these Algorithms were selected:
The custom hash table was selected because vehicle registration numbers provide a useful way to identify individual records. It allows efficient average-case lookup.
Linear search demonstrates a straightforward searching method that can work with unsorted records.
Merge sort was selected because it is more efficient for larger collections than basic sorting methods such as bubble sort and selection sort.
Together, these choices demonstrate different approaches to organising, searching and sorting information.

**Project Structure:**
The project is separated into different Python files to keep the application organised.

main.py-  Runs the Tkinter graphical interface and connects the application features.
vehicle.py-  Defines the Vehicle class and validates vehicle information.
hash_table.py-  Implements the custom hash table.
inventory.py-  Manages vehicle records and inventory operations.
searching.py-  Contains the linear search algorithm.
sorting.py-  Contains the merge sort algorithm.
storage.py-  Saves and loads vehicle records using JSON.
tests-  Contains automated unit tests.
assets-  Stores vehicle photographs used by the interface.

**Summary:**
The application combines a custom hash table, linear search, merge sort and Python lists to manage vehicle records. Each algorithm and data structure has a specific purpose, helping demonstrate how algorithm selection affects software efficiency and performance.