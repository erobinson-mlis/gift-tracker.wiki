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

### Main menu
* From the following menu, make a selection for viewing existing records or adding new records.
```Please select mode 
                   
> View all records 
  Add new record   
  Close       
````

* Select `View all records` to view the list of saved records.
- Select `Add new record` to create new gift idea record and save it to the data store.
- Enter `Close` to exit the application and return to the terminal.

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

Enter Eric's birthday: (DD-MM-YYYY): 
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

#### Exiting the application
* Selecting `Close` from the main menu will exit the application.
- The system will present a brief exit message and return to the terminal prompt.


