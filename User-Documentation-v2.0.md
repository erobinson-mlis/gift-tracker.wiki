This document demonstrates for application users how to run GiftTracker and use the running application. 

## Running the application
* Follow the instructions in the [Deployment Documentation](https://github.com/erobinson-mlis/gift-tracker/wiki/Deployment-Documentation) to deploy and run the application on your local system.


## Usage 

### Splash screen
* When the application loads, you will be presented with a welcome message. Simply press any key to continue to use the software.
```        
               🎁GiftTracker🎁

Welcome to GiftTracker, an app for storing names, 
birthdays, and gift ideas to simplify gift idea 
tracking.

Press any key to continue.
```

## Main menu
* From the following menu, make a selection for viewing existing records or adding new records. You can move the selection arrow by pressing up and down arrows on the keyboard.
```Please select mode 
                   
> View all records 
  Add new record
  User account
  Exit       
````

* Select `View all records` to view the list of saved records.
- Select `Add new record` to create new gift idea record and save it to the data store.
- Enter `Exit` to exit the application and return to the terminal.

### Viewing existing gifting records
* Selecting `View all records` from the main menu will present the user with a list of all previously entered records. 
```
Loading data from file...

Name: Allen Smith
Birthday: 01-01-2004
Gift Idea: Book on C#
Vendor: Amazon
Vendor URL: amazon.com
Price Range: $40

Name: Barbara Jones
Birthday: 02-02-2002
Gift Idea: Coffee cup
Vendor: Amazon
Vendor URL: amazon.com
Price Range: $15

Press any key to continue.
```
- This display will remain until the user presses another key to continue
- Pressing any key will return the user to the main menu.

### Data files
- The system will store all records in a local `.txt` file. 

- If a file does not yet exist, such as on initial running of the application, the system will create a data file. 
```
No datafile present.
>>> Creating new datafile...

Press any key to continue.
```

- Viewing an empty data file will prompt the system to display a message that there is no data. Return to the main menu by pressing any key and select `add` to add new records to your data file.
```
Loading data from file...

Data file is currently empty.
Return to menu to add new records.

Press any key to continue.
```
- Return to the main menu by pressing any key and select `Add new record` to create gift records in your data file.

### Entering gift tracking records

- Selecting `Add new record` from the main menu will present the user with a series of data fields. 
    - The system will display `Let's create a new record...` and begin to prompt the user for recipient and gift information.
    -  All fields other than first name are *optional* and can be left blank by simply pressing enter. 

#### Enter information for the gift recipient.
- You will be prompted to enter the first name of the gift recipient. 
- Enter the first name and press `Enter`.
    - The system will automatically convert entries to sentence case.
    - **Note this field is required and cannot be left blank.**
    -  A message will prompt you to enter non-valid data if you try to leave this field empty. 

```Let's create a new record...

Enter first name: 
>
```
- Enter the last name of the gift recipient and press `Enter`.
    - The system will automatically convert entries to sentence case.
- Enter the birthday of the recipient and press `Enter`.
    - The birthdate must be entered in `DD-MM-YYYY` format to support upcoming system features such as birthday reminders, etc. 
    - If an invalid birthdate is entered, the system will re-prompt the user to enter a birthdate in the required format.
```
Enter Tom's birthday: (DD-MM-YYYY): 
12-31-2000
Invalid format. Please enter the date as DD-MM-YYYY (e.g., 31-12-2010).

Enter Tom's birthday: (DD-MM-YYYY): 
31-12-2000
```
#### Enter additional gift recipient and gift details. 
- Enter a description of the gift item for this recipient. 
    - This can be any text on a single line. Pressing `Enter` will submit the description.
- Enter an optional vendor/retailer name for the item.
- Enter an optional URL for a vendor website for this item if available.
- Enter a price suggestion for this gift. 

##### Saving the recipient record
-  Once all data fields have been entered for a record (or left blank), the system will list the data as entered for confirmation. 
```
Please confirm the data below:

Name: Charlie Anderson
Birthday: 03-03-2003
Gift Idea: Basketball
Vendor: Big 5 Sports
Vendor URL: big5sports.com
Price Range: $15

Is this correct
               
> yes          
  no           
  cancel   
```
- If the data is correct, enter `yes` to save the new record to your datafile.
    - Saving the data adds the record to the local data store.
- If the data is not correct, enter `no`, and the file will not be saved. You can select `Add new record` from the main menu to reenter the data.

* Returning to the main menu
- Pressing any key after the data has been saved will return you to the main menu.


## User Account Menu
The user can enter personal account information to enable calendar synchronization and SMS alerts for important occasions. While the user can currently enter the data for their accounts, the alert and synchronization features are not currently available, but are planned for GiftTracker v3.0.
* Selecting `User account` from the main menu will bring you to the User Account Menu. Here you can manage your email address and SMS accounts for synchronizing recorded occasions with calendars and receiving SMS notiifications. From here you can either add user information, or view the current user information.

***Note that while users can currently enter their account information, alerts and synchronization are planned to be released with v3.0.***
```
Select mode

> View user account
  Edit user account
  Go back
```
#### Editing user account information
* Selecting `Edit user account` will prompt you to enter your name, email address and telephone number. 
  - To ensure valid data for calendar synchronization, you must use a properly formatted email address. 
    - If you attempt to enter an invalid email address, you may be prompted with an `Invalid format` message.
    - Re-enter your email, making sure that periods and the @ symbol are properly placed.
```
Please enter your email address:
bob.smith.nasa.gov

Invalid email format. Please try again.

Please enter your email address:
bob.smith@nasa.gov
```
  - Similarly if you attempt to enter an invalid telephone number, you may also be prompted with an `Invalid format` message.
    - Follow the prompt and ensure that your entry is a 10-digit number separated by hyphens, e.g., `555-222-3333`.
```
Enter your telephone number: 
555-222-333
Invalid format. Please enter a 10-digit number (###-###-####).

Enter your telephone number: 
555-222-3333
```
* Once your information has been entered, you will be presented with the entered information for confirmation.
  - Select `yes` to confirm and save your account data.
  - Select `no` or `cancel` to begin again. 
```
Please confirm the data below:

Name: Bob Jones
Email: bob.jones@nasa.gov
Telephone/SMS number: 555-222-3333

Is this correct
               
> yes          
  no           
  cancel
```  
* When editing existing account data, if the current information is correct, you may just press `Enter` to retain that information without change. 

#### Viewing user account information
* Selecting `View user account` from the User Account Menu will display the current user account information
```
Loading data from file...

Name: Bob Jones
Email: bob.jones@nasa.gov
Telephone/SMS number: 555-222-3333

Press any key to continue.
```
- When you are finished viewing the information, simply press a key to continue.

### Overwriting Existing User Data
* Only one user account can be represented in the user account data. Should you attempt to add a new user when there is already an existing user, you will be prompted to be sure that you want to overwrite the data.
  - If you would like to overwrite the existing user account data, select `yes` to overwrite. 
  - If you do not wish to overwrite your existing data, select `no` or `cancel`.
```
User account file has already been created.
Only one user account is currently allowed.

Would you like to overwrite the data?
                                     
> yes                                
  no                                 
  cancel   
```

### Exiting the application
* Selecting `Exit` from the main menu will exit the application.
- The system will present a brief exit message and return to the terminal prompt.
```Loading data from file...