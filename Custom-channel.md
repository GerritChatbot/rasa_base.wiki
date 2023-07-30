In addition to already supported buttons that trigger intents such as:
```
  utter_pay_by_cash:
    - text: If you prefer to pay by cash you can pick up the ESNcard in person during
        our office hours
      button_type: vertical
      buttons:
        - title: Show office hours
          payload: /office_hours
```

New button types are introduced (vertical_url and inline_url) that add Rasa support for Telegram url button functionality:
```
responses:
  utter_ryanair_discount:
    - text: |-
        For the Ryanair discount, you have to register your ESNcard.
        Then you have to log in to Ryanair and go to ERASMUS column and fill in your personal details. 
        You have to make sure that your personal details are the same 
        as you have in your ESNcard registration.
      button_type: vertical_url
      buttons:
        - title: Register ESNcard
          url: "http://esncard.org"
```