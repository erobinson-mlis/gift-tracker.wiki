Create a software that simplifies gift idea tracking and purchasing for birthdays and other occasions.

### Use Cases

#### UC1: A user shall record gift data for gift recipients.
  - *Functional requirements*
    - [FR1.1 A user shall create a recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/3)
    - [FR1.2 A user shall record the name of the recipient in the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/4)
        - [FR1.2.1 The recipient first name shall be a minimum requirement for a record.](https://github.com/erobinson-mlis/gift-tracker/issues/55)
        - [FR1.2.2 The recipient first and last shall be saved with consistent first letter capitalization.](https://github.com/erobinson-mlis/gift-tracker/issues/85)
    - [FR1.3 A user shall record the birthdate of an recipient in the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/5)
        - [FR 1.3.1 The birthdate shall be validated to ensure interoperability.](https://github.com/erobinson-mlis/gift-tracker/issues/56)

    - [FR1.4 A user shall record other important gifting dates (e.g., Christmas, Channukah) in the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/6)
    - [FR1.5 A user shall record a list of gift ideas in the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/7)
    - [FR1.5.1 A user shall enter a gift description in the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/31)
    - [FR1.5.2 A user shall enter gift information (item, price, and optional purchase URL) in the gift field of the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/32)
    - [FR1.6 A user shall select 'Create Record' operation mode to enter a new recipient.](https://github.com/erobinson-mlis/gift-tracker/issues/8)
    - [FR1.7 A user shall confirm record creation details before saving to datafile.](https://github.com/erobinson-mlis/gift-tracker/issues/39) 
    - [FR1.8 A user shall use an interactive menu for all database interactions.](https://github.com/erobinson-mlis/gift-tracker/issues/61)


  - *Non-functional requirements*
    - [NFR1.1 The interface shall be intuitive and simple to use.](https://github.com/erobinson-mlis/gift-tracker/issues/9)
    - [NFR1.2 A trained user shall be able to create and save a new record in under 1 minute.](https://github.com/erobinson-mlis/gift-tracker/issues/10)
   

#### UC2: A user shall save recipient records to a persistent data file
  - *Functional requirements*
    - [FR2.1 A user shall save new recipient records to the persistent data file upon creation.](https://github.com/erobinson-mlis/gift-tracker/issues/12)
    - [FR2.2 If no recipient data file is present (e.g., new user), one will be created.](https://github.com/erobinson-mlis/gift-tracker/issues/92)
  - *Non-functional requirements*  
    - [NFR2.1 Database should scale up to 1000 entries without significant impact to use.](https://github.com/erobinson-mlis/gift-tracker/issues/14)
    - [NFR2.2 The data file shall be saved to persistent memory within 2 seconds.](https://github.com/erobinson-mlis/gift-tracker/issues/15)

#### UC3: A user shall read the database to examine recipient information.
  - *Functional requirements*
    - [FR3.1 A user shall select 'Load Data' to read data from the persistent data file.](https://github.com/erobinson-mlis/gift-tracker/issues/16)
    - [FR3.2 A user shall select a recipient by name to view the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/17)
    - [FR3.3 A user shall view a list of upcoming gifting dates.](https://github.com/erobinson-mlis/gift-tracker/issues/18)
  - *Non-functional requirements*
    - [NFR3.1 The user should be able to load the data file for viewing within 2 sec.](https://github.com/erobinson-mlis/gift-tracker/issues/34)

#### UC4: A user shall receive automated reminder announcements ahead of gifting dates.
  - *Functional requirements*
    - [FR4.1 A user shall login to their personal account to manage their data.](https://github.com/erobinson-mlis/gift-tracker/issues/19)
    - [FR4.2 A user shall enter their account email to receive email reminders.](https://github.com/erobinson-mlis/gift-tracker/issues/20)
    - [FR4.3 A user shall enter their account phone number to receive SMS reminders.](https://github.com/erobinson-mlis/gift-tracker/issues/21)
    - [FR4.4 The system shall send the user an event reminder by email and SMS 2 weeks before important dates.](https://github.com/erobinson-mlis/gift-tracker/issues/22)
    - [FR4.5 Event reminders should be sent out daily at 10:00 hours.](https://github.com/erobinson-mlis/gift-tracker/issues/23)*
  - *Non-functional requirements*
    - [NFR4.1 Once account information is entered, reminders should be sent without action from the user.](https://github.com/erobinson-mlis/gift-tracker/issues/24)

#### UC5: A user shall enter spending suggestions into recipient records.
  - *Functional requirements*
    - [FR5.1 A user shall optionally enter a suggested gift cost (min/max) in a recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/25?reload=1)
    - [FR5.2 A user shall optionally enter a suggested amount (min/max) for specific occasions.](https://github.com/erobinson-mlis/gift-tracker/issues/26)

#### UC6 Recipient shall create, save, and view a personal user account data file.
  - *Functional requirements*
    - [FR 6.1 A user shall enter their first and last name as user data.](https://github.com/erobinson-mlis/gift-tracker/issues/67)
    - [FR 6.2 A user shall enter their email address as user data.](https://github.com/erobinson-mlis/gift-tracker/issues/68)
      - [FR 6.2.1 The system shall validate the email address by ensuring proper format.](https://github.com/erobinson-mlis/gift-tracker/issues/74)
    - [FR 6.3 A user shall enter their telephone/SMS number as user data.](69)
      - [FR 6.3.1 The system shall validate the telephone/SMS number by ensuring proper format.]()
    - [FR 6.4 A user shall save their user information (first name, last name, email address, and telephone number to a persistent data file.](https://github.com/erobinson-mlis/gift-tracker/issues/70)
    - [FR 6.5 A user shall load and view their user account data.](https://github.com/erobinson-mlis/gift-tracker/issues/71)
    - [FR 6.6 A user shall rewrite new user account data to the user account file at will.](https://github.com/erobinson-mlis/gift-tracker/issues/72)
    - [FR 6.7 A user shall be prompted with confirmation before overwriting existing a user account data file.](https://github.com/erobinson-mlis/gift-tracker/issues/73)
    - [FR 6.8 If no user data file is present, a new file shall be created.](https://github.com/erobinson-mlis/gift-tracker/issues/86)


#### UC7 Recipient records shall integrate with online calendar, such as Google Calendar.
  - *Functional requirements*
    - [FR7.1 A user shall securely enter account credentials for a Google cloud account.](https://github.com/erobinson-mlis/gift-tracker/issues/27)
        - [FR7.1.1 A user shall save the SMTP server address to their user account for accessing cloud services.](https://github.com/erobinson-mlis/gift-tracker/issues/87)
        - [FR7.1.2 A user shall save their SMTP email address to their user account for accessing cloud services.](https://github.com/erobinson-mlis/gift-tracker/issues/88)
        - [FR7.1.3 A user shall save the SMTP email password to their user account for accessing cloud services.](https://github.com/erobinson-mlis/gift-tracker/issues/89)

    - [FR7.2 The system shall synchronize persistent data with the user's calendar account.](https://github.com/erobinson-mlis/gift-tracker/issues/28)
    - [FR7.3 The calendar account shall be synchronized upon the entry of a new recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/29)
  - *Non-functional requirements* 
    - [NFR7.3 A user with account credentials should be able to set up account synchronization within 10 minutes.](https://github.com/erobinson-mlis/gift-tracker/issues/30)

### Constraints
1. System should run in a .NET 8.0 console
2. The system should run without an active internet connection.
3. Calendar integration security should meet local data security regulations.

### Preliminary Feature Priorities
#### High priority
- *Record entry (FR1.1-1.6)* 
  - necessary to have existing records in order to implement other functions
- *Persistent data store (FR2.1-2.2)*
  - persistent data needed for all later recall events
- *View recipient data by name (FR3.1-3.2)*
  - this would appear to be the most critical aspect in data retrieval
  - it is also closely tied to the record data structure

#### Medium priority
- *View upcoming events (FR3.3)*
  - this is an important feature for gift planning
  - must occur after records and storage are functionally complete
- *User information for reminder message data (FR4.1-4.3)*
  - depends on existence of stored records and retrieval
- *Reminder messages (FR4.4-4.5)*
  - must occur after data for reminders can be recorded
  - moderately important feature for functionality

#### Low priority
- *Secure Google account credentials (FR6.1)*
  - security likely involves expertise beyond the current team
  - lower priority allows development of additional team skills
- *Secure Google Calendar Integration (FR6.2-6.3)*
  - security likely involves expertise beyond the current team
  - lower priority allows development of additional team skills

- Spending suggestion data for recipient records (FR5.1-5.2)*
  - this functionality appears to be less likely to be used 
  - can be added at any point after records, but not critical function
