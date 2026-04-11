## Domain Model
### Class Diagram
<img width=100% alt="SystemClassDiagramV2 0" src="https://github.com/user-attachments/assets/99a6d1e7-117a-4058-9836-300c764e1683" />

### Activity Diagrams
<img width=100% alt="Activity-Diagram-Add-User" src="https://github.com/user-attachments/assets/5c3379a9-56ce-4a14-9e1c-d4a6b8b28ae4" />
<img width=100% alt="Activity-Diagram-View-User" src="https://github.com/user-attachments/assets/c01fb2b4-19f1-4543-9c85-8034c5d55d7b" />
<img width=100% alt="Activity-Diagram-Add-Recipient-Record" src="https://github.com/user-attachments/assets/4f019a2d-e1c1-45e9-a277-42d1b24fe17d" />
<img width=100% alt="Activity-Diagram-View-Recipient-Record" src="https://github.com/user-attachments/assets/208aa2fa-9257-4727-838c-4c66a502c91e" />
<img width=100% alt="Activity-Diagram-Edit-Recipient-Record" src="https://github.com/user-attachments/assets/272321f2-3d73-4b38-b688-ae9d02a7687d" />





## Architecture
### System Architecture
<img width=100% alt="GiftTracker-System-Architecture" src="https://github.com/user-attachments/assets/cf72c9a0-c82e-4b08-888e-309a8f347a02" />

### UI Architecture
<img width=100% alt="GiftTracker-UI-Architecture" src="https://github.com/user-attachments/assets/6b731e54-237e-4317-b28e-b67c7c7f5439" />

## User Interface Logic
### Add Recipient Record (console interface)
Loop Main: `LOOP_MAIN_MENU`
  - Select `mode` > (`Records`, `User Information`, `Exit`)
    - Records
        - Enter loop: `RECORDS_MODE_LOOP
        - Select `record_mode` > (`Add`, `View`, `Edit`)
          - if `Add`
             - Enter loop: `LOOP_ADD_RECORD`
               - Enter record data
                 - Enter recipient first name: `firstName`
                 - Enter recipient last name: `lastName`
                 - Enter birthdate: `Birthdate`
                 - Enter gift description: `giftDescription`
               - Display `Confirm record entry?`
               - Enter loop: `YES_NO_LOOP`
                 - Select > (`Yes`, `No`)
                 - if `Yes`: 
                   - Enter loop: `LOOP_ADD_RECORD`
                 - if `No`:
                   - Return to `LOOP_MAIN_MENU`
               - "Enter another record?"
                 - Enter loop: `YES_NO_LOOP`
                   - Select  > (`Yes`, `No`)
                   - if Yes: 
                     - Return to loop: `LOOP_ADD_RECORD`
                   - if No:
                    - Return to `LOOP_MAIN_MENU`

### View Recipient Record (console entry)
Loop Main: `LOOP_MAIN_MENU`
  - Select mode > (`Records`, `User Information`, `Exit`)
    - if `View
      - Enter View loop: `LOOP_RECORDS`:
        - Select view (View Record, View upcoming dates)
          - if `View record`:
            - Enter loop: `LOOP_VIEW_RECORD`
              - Display record selection: `select_record`
                - Select recipient name
                - Submit
              - Display recipient record
              - Return to `LOOP_RECORDS`

### Add User Account Information (Console interface)
Loop Main: `LOOP_MAIN_MENU`
  - Select `mode` > (`Records`, `User Information`, `Exit`)
    - if `User Information`
        - Enter loop: `USER_MODE_LOOP
        - Select user mode > (`Add`, `View`)
          - if `Add`
             - Enter loop: `LOOP_ADD_USER`
               - Enter user data
                 - Enter user first name: `firstName`
                 - Enter user last name: `lastName`
                 - Enter user email address: `emailAddress`
                 - Enter user's SMS/telephone number: `smsNumber`
               - Confirm record entry
               - Enter loop: `YES_NO_LOOP`
                 - Select > (`Yes`, `No`)
                 - if `Yes`: 
                   - Save data to `userInformationFile`
                   - Return to loop: `MAIN_MENU_LOOP`
                 - if `No`:
                   - Return to loop `LOOP_ADD_USER`


### See [UI Prototypes](https://github.com/erobinson-mlis/gift-tracker/wiki#prototypes) for visual GUI interface