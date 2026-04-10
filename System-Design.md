## Domain Model
### Class Diagram
v2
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
### Record entry (console interface)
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

### View upcoming dates (console entry)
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

### View record (console entry)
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

### See [UI Prototypes](https://github.com/erobinson-mlis/gift-tracker/wiki#prototypes) for visual GUI interface