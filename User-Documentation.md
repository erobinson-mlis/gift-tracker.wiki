This document demonstrates for application users how to run and use the running application. 

### Running the application
* Follow the instructions in the [Deployment Documentation](https://github.com/erobinson-mlis/gift-tracker/wiki/Deployment-Documentation) to deploy and run the application on your local system.

### Usage 
#### Main menu
* When the application loads, you will be presented with a selection for viewing records or adding records.
    * Enter `view` to view the list of already created records.
    * Enter `add` to add an additional record to the data store.
    * Enter `exit` to exit the application and return to the terminal.

#### Viewing existing gifting records
* Selecting `view` from the main menu will present the user with a list of all previously entered records. 
    * This display will remain until the user presses another key to continue
    * Pressing a key will return the user to the main menu.
* Data files
    * The system will store all records in a local `.txt` file. 
    * If a file does not yet exist, such as on an initial run of the application, the system will create a data file and inform you of its location. 
    * Viewing an empty data file will prompt the system to display a message that there is no data. Return to the main menu by pressing any key and select `add` to add new records to your data file.

#### Entering gift tracking records
* Selecting `add` from the main menu will present the user with a series of data fields. 
    * The system will display "Let's create a new record..."
    * Enter information for the gift recipient.
        * You will be prompted to enter the first name of the gift recipient. 
            * Enter the first name and press `Enter`.
            * The system will automatically convert entries to sentence case.
            * **Note this field is required and cannot be left blank.**
        * Enter the last name of the gift recipient and press `Enter`.
            * The system will automatically convert entries to sentence case.
        * Enter the birthday of the recipient and press `Enter`.
            * While you may enter dates in whatever form you choose, we recommend following the `DD-MM-YYYY` format to best enable future features, such as birthday reminders, etc. 
    * Enter additional gift recipient and gift details. 
        * All fields other than first name are *optional* and can be left blank by simply pressing enter. 
        * Enter a description of the gift item for this recipient. 
            * This can be any text on a single line. Pressing `Enter` will submit the description.
        * Enter an optional vendor/retailer name for the item.
        * Enter an optional URL for a vendor website for this item if available.
        * Enter a price suggestion for this gift. 

* Saving the recipient record
    * Once all data fields have been entered (or left blank), the system will list the data as entered for confirmation. 
        * If the data is correct, enter `yes` to save the new record to your datafile.
        * If the data is not correct, enter `no`, and the file will not be saved. You can then select `add` to re-enter the data and reconfirm. 
    * Saving the data adds the record to the local data store.

* Adding another record
    * Once a new record has been saved, you can easily enter another by entering `add` at the prompt.

* Returning to the main menu
    * If you would not like to enter more records, enter `menu` to return to the main menu.
    * From there you may either `view` your new records, or `exit` the application














