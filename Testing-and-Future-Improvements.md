**Testing Overview:**
Testing was carried out to check that the Vehicle Inventory Management System works correctly and that its main features produce the expected results.
Python's built-in unittest framework was used to run automated tests on the application.
A total of 11 automated tests were completed successfully, with no failures or errors.

**Automated Testing Results:**
The following tests were carried out:

Hash table insert, get and remove - Checks storing, retrieving and deleting records, including collisions. - Passed
Hash table update - Checks updating an existing key. - Passed
Inventory operations - Tests adding, looking up, preventing duplicate records and deleting vehicles. - Passed
Inventory sort and filter - Checks sorting and filtering vehicle records. - Passed
JSON save and load - Checks that vehicle information can be saved and loaded. - Passed
Large integer and inventory - Checks handling larger values and a larger collection. - Passed
Linear search - Checks that vehicles can be found using linear search. - Passed
Merge sort - Checks that vehicle records are sorted correctly. - Passed
Negative mileage validation - Checks that negative mileage is rejected. - Passed
Vehicle update - Checks that existing vehicle information can be updated. - Passed
Vehicle normalisation - Checks that registration numbers and makes are formatted consistently. - Passed

**Test Execution:**
The automated tests were run using the following PowerShell command:
python -m unittest discover -s .\tests -p "test_*.py" -v
The terminal displayed the following summary:
Tests run: 11
Failures: 0
Errors: 0
Overall result: OK
This confirms that all 11 automated tests passed successfully in the tested environment.

**Importance of Testing:**
Testing helps identify problems and confirms that individual parts of the application work as expected.
The tests cover important areas, including data validation, searching, sorting, hash table operations and JSON storage.
Although all automated tests passed, additional manual testing of the graphical interface is useful to check the buttons, vehicle photographs, user input and overall usability.

**Future Improvements:**
There are several ways the Vehicle Inventory Management System could be improved in the future:
Advanced searching: Add more search options, such as searching by make, model, fuel type or price range.
User login: Introduce accounts and passwords to restrict access to authorised users.
Database integration: Replace or extend JSON storage with an SQLite database to support larger inventories.
Improved reporting: Add reports showing the number of vehicles, average prices and available stock.
Image management: Allow users to upload or change vehicle photographs when adding or updating records.
Improved interface: Add further design improvements to make the application easier to navigate.
These improvements could make the application more useful and suitable for managing a larger vehicle inventory.

**Conclusion:**
The testing process demonstrated that the main tested components of the Vehicle Inventory Management System work correctly. All 11 automated tests passed successfully. The project also provides opportunities for future development, particularly through improved searching, database integration and additional reporting features.