# 🎁 GiftTracker 🎁

Welcome to the **GiftTracker** wiki!

## Project Scenario
### A Day in the Life of Emma

**Morning**

Emma scrolls through social media and notices it’s her friend Olivia’s birthday. “Oh no! I totally forgot,” she thinks.She scrambles to find a last-minute gift but wishes she had planned ahead.

**Late Morning**

At a coffee shop, Emma overhears a colleague mentioning how they keep a list of gift ideas for friends and family throughout the year. “That’s such a good idea,” she thinks, recalling that her dad mentioned a book he wanted a few months ago—but she never wrote it down.

**Lunch**

During lunch, Emma sees an ad for a cool new gadget that would be perfect for her brother. She thinks, “His birthday isn’t for a few months, but I should remember this.” However, she knows she’ll probably forget by the time she needs to buy it.

**Afternoon**

Emma texts her friend James to confirm plans for a holiday gift exchange. “Wait, what did we set as the price limit?” she wonders. She scrolls through old messages, struggling to find the details.

**Evening**

At the end of the day, Emma reflects on how much she loves giving thoughtful gifts but hates the stress of last-minute shopping.“If I had a way to track upcoming occasions and save gift ideas, I’d never be caught unprepared again,” she resolves.

## Business Requirement
Create a software that simplifies gift idea tracking and purchasing for birthdays and other occasions.

### Use Cases

#### UC1: A user shall record gift data for gift recipients.
  - *Functional requirements*
    - [FR1.1 A user shall create a recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/3)
    - [FR1.2 A user shall record the name of the recipient in the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/4)
    - [FR1.3 A user shall record the birthdate of an recipient in the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/5)
    - [FR1.4 A user shall record other important gifting dates (e.g., Christmas, Channukah) in the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/6)
    - [FR1.5 A user shall record a list of gift ideas in the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/7)
    - [FR1.5.1 A user shall enter the name of a gift in the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/31)
    - [FR1.5.2 A user shall enter gift information (item, price, and optional purchase URL) in the gift field of the recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/32)
    - [FR1.6 A user shall select 'Create Record' operation mode to enter a new recipient.](https://github.com/erobinson-mlis/gift-tracker/issues/8)
  - *Non-functional requirements*
    - [NFR1.1 The interface shall be intuitive and simple to use.](https://github.com/erobinson-mlis/gift-tracker/issues/9)
    - [NFR1.2 A trained user shall be able to create and save a new record in under 1 minute.](https://github.com/erobinson-mlis/gift-tracker/issues/10)
   

#### UC2: A user shall save recipient records to a persistent data file
  - *Functional requirements*
    - [FR2.1 A user shall save new recipient records to the persistent data file upon creation.](https://github.com/erobinson-mlis/gift-tracker/issues/12)
    - [FR2.2 A user shall select 'Read Data' mode to view records.](https://github.com/erobinson-mlis/gift-tracker/issues/13)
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

#### UC6 Recipient records shall integrate with online calendar, such as Google Calendar.
  - *Functional requirements*
    - [FR6.1 A user shall securely enter account credentials for a Google cloud account.](https://github.com/erobinson-mlis/gift-tracker/issues/27)
    - [FR6.2 The system shall synchronize persistent data with the user's Google Calendar account.](https://github.com/erobinson-mlis/gift-tracker/issues/28)
    - [FR6.3 The user account shall be synchronized upon the entry of a new recipient record.](https://github.com/erobinson-mlis/gift-tracker/issues/29)
  - *Non-functional requirements* 
    - [NFR6.3 A user with account credentials should be able to set up account synchronization within 10 minutes.](https://github.com/erobinson-mlis/gift-tracker/issues/30)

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


### Prototypes
#### Prototype V1
<img width=100% alt="GiftTracker-prototpye-0 2" src="https://github.com/user-attachments/assets/158cc312-a007-4484-a28d-6668a5de637d" />

#### Prototype V2
<img width=100% alt="image" src="https://github.com/user-attachments/assets/0bca8d41-00fd-4215-bca9-3669bb1dda47" />

## System Design
### Domain Model
#### Class Diagram
<img width=100% alt="GiftTracker-Class-Diagram" src="https://github.com/user-attachments/assets/a94e540e-c263-4d01-81f4-888b38690fe3" />

#### Activity Diagram
<img width=100% alt="GiftTracker-Activity-Diagram" src="https://github.com/user-attachments/assets/74603bbb-eede-4e98-a2a3-d9f3fb8c54f6" />

### Architecture
#### System Architecture
<img width=100% alt="GiftTracker-System-Architecture" src="https://github.com/user-attachments/assets/cf72c9a0-c82e-4b08-888e-309a8f347a02" />

#### UI Architecture
<img width=100% alt="GiftTracker-UI-Architecture" src="https://github.com/user-attachments/assets/6b731e54-237e-4317-b28e-b67c7c7f5439" />

### User Interface Logic
#### Record entry (console interface)
Loop Main: `MAIN_LOOP`
  - Select mode > (Create record, View, Exit)
  - Create record
    - Enter loop: `LOOP_RECORD_CREATION`
        - Enter recipient name: `recipient_name`
        - Enter birthdate: `recipient_birthdate`
        - Enter gift description: `gift_description`
        - Enter gift price (optional): `gift_price`
        - Enter vendor name (optional): `vendor_name`
        - Enter vendor URL (optional): `vendor_url`
        - Select Save data
        - Save data : `datafile.json`
        - Display "Enter another record?"
        - Select (Yes, No)
         - if Yes: 
           - Enter loop: `LOOP_RECORD_CREATION`
         - if No:
           - Return to `MAIN_LOOP`

#### View upcoming dates (console entry)
Loop Main: `MAIN_LOOP`
  - Select mode > (Create record, View, Exit)
    - View
      - Enter View loop: LOOP_VIEW:
        - Select view (Record, Upcoming dates)
          - Upcoming dates
            - Enter loop: `LOOP_UPCOMING_DATES`
              - Display upcoming dates: `display_upcoming_dates`
              - Select (Go back, Home, Exit)
                - if Go back:
                  - Enter Select view loop : SELECT_VIEW
                - if Home: 
                  - Return to `MAIN_LOOP`
                - if Exit:
                  - END

#### View record (console entry)
Loop Main: `MAIN_LOOP`
  - Select mode > (Create record, View, Exit)
    - View
      - Enter View loop: LOOP_VIEW:
        - Select view (View Record, View upcoming dates)
          - View record
            - Enter loop: `LOOP_VIEW_RECORD`
              - Display record selection: `select_record`
                - Enter recipient name
                - Submit
              - Display recipient record : `record_id`
              - Select (Go back, Home, Exit)
                - if Go back:
                  - Enter Select view loop : SELECT_VIEW
                - if Home: 
                  - Return to `MAIN_LOOP`
                - if Exit:
                  - END

#### See [UI Prototypes](https://github.com/erobinson-mlis/gift-tracker/wiki#prototypes) for visual GUI interface

