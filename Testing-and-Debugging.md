problem 1: vehicle image wasn't loading 
One problem was that vehicle pictures might not display in the application. This could happen if an image was missing from the assets folder, had an incorrect filename or was not a valid image file. This would affect the appearance of the application because users would not be able to see the pictures alongside the vehicle details.

how i fixed it:
I checked that the assets folder was included in the project and that the image filenames matched the filenames used in the program. I also checked that the images were in PNG format, which is supported by the Tkinter image-loading method used in my application.The program checks whether an image file exists before attempting to display it. It also handles image-loading errors using exception handling. This prevents a missing or invalid image from crashing the whole application.

how i tested the code:
I checked the vehicle cards in the application to make sure the available pictures displayed correctly. I also reviewed the image-loading code to confirm that missing or invalid images would be handled without stopping the program.

problem 2: incorrect vehicle information 
Another fault was that users entering incorrect information when adding or updating a vehicle. For example, a user might enter letters instead of numbers for the vehicle's year or mileage, enter a negative price or leave an important field empty. Without validation, this could cause errors or allow incorrect information to be stored.

how i fixed it:
I used input validation in the application. The program converts the year and mileage into integers and the price into a number. If the user enters an invalid value, the application catches the error and displays a message instead of allowing the invalid information to continue. The vehicle.py file also checks that the registration, make and model are provided. It checks that the year is between 1886 and 2100 and that mileage and price are not negative. Vehicle registrations are also converted to uppercase to keep the information consistent.

how i tested it:
I used automated tests to check that the vehicle information was handled correctly. For example, the tests checked that negative mileage was rejected and that vehicle registration and make values were normalised correctly.

problem 3: loading saved vehicle data 
A further possible problem was that the application might not load the saved vehicle information correctly. This could happen if the JSON file was missing, damaged or contained information in an unexpected format. If the program could not read the file, the user might not see their saved inventory.

how i fixed it:
I used error handling in the storage.py file to manage the loading and saving of vehicle information. The program checks whether the JSON file exists. If it does not exist, the loading function returns an empty list. The main application also handles file and data errors. If loading fails because of an invalid JSON file or an operating system error, the application uses the sample vehicle records instead. This helps prevent a problem with the saved file from stopping the application from opening. 

how i tested it:
I used an automated test to save vehicle information into a temporary JSON file and then load it again. The test checked that the vehicle registration was still correct after loading.

automated testing:
I used Python's built-in unittest framework to test the main parts of the system. The tests were stored in the tests folder in a file called test_inventory.py. I ran the tests using the following command in the VS Code terminal:
python -m unittest discover -s .\tests -p "test_*.py" -v

The automated tests checked:
Vehicle registration and make formatting.
Rejection of negative mileage.
Hash table insertion, lookup, deletion and handling of collisions.
Updating an existing hash table entry.
Adding, finding, updating and deleting vehicles.
Linear search for a vehicle.
Merge sort ordering.
Inventory sorting and filtering.
Saving and loading vehicle information using JSON.
Handling a large number of vehicles.

test result:
Ran 11 tests in 0.031s
OK

This means all 11 existing automated tests passed, with no reported failures or errors.
The tests helped confirm that the main inventory functions were working correctly. They also gave me confidence that the searching, sorting, hash table and data storage features were behaving as expected.

conclusion:
Working through these faults helped me understand why error handling and automated testing are important in software development. I considered problems involving vehicle images, incorrect user input and saved JSON data, and reviewed how the application handles each situation. The successful result of the 11 automated tests showed that the tested features were working correctly. Testing also helped me identify which parts of the system were covered by automated checks and which parts, such as the graphical interface and vehicle pictures, needed to be checked manually. Overall, this process improved my understanding of debugging, validation, exception handling and testing in Python.