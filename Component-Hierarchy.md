# Slim Component Hierarchy

## **General**
### **App**
  - **Splash**
    - Info about app. Links to sign up, log in, log in as guest. Links to github/linkedin/etc.

  - **Sign Up**
    - Form for new user info.

  - **Log In**
    - Form for log in info.

  - **ChatWindow**
    - **Searchable Channel Table**
      - _Channel Table Utility_ (upper left)
        - User Information
        - Search Bar (Channel) (Jump to...)
      - _Channels Index_
        - Channel Category Row (2x, Channel or DM)
          - Channel Row (Single Item)
    - **Upper Nav**
      - _Left Nav_
        - Channel Name
        - Participation Count
        - (BONUS, add star, add topic...)
      - _Right Nav_
        - Search Bar (User)
        - (BONUS, info, settings...)
    - **Message Feed**
      - _DayBox Message Index_
        - Message Component
    - **New Message Form**

  - **Modals**
    - _Search_
      - Channel Search
      - DM Search
      - User Search Index (modal dropdown)
      - (BONUS User Search for invitations)
    - _CreationForm_
      - New Channel
      - New DM
    - (BONUS) _UserInfo_


## Session
    - New session form

## Search