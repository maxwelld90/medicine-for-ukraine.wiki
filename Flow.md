# User Interaction Flow <a href="https://medicineforukraine.org"><img align="right" width="160" src="./.img/logo.svg" /></a>

1. We ask the user to select a country that has delivery addresses available (currently Spain or Poland) – API call `/countries/`
2. We ask which type of equipment they want to donate (medical or defence)
3. We show the list of items available in this country (maybe highlighting the ones that have high priority), this is the API call `items/<str:equipment_type>/<str:country_code>`
4. The user selects one item, we store its number (item_index) and show the list of links to buy it: API call `links/<str:equipment_type>/<str:country_code>/<int:item_index>`
5. The user gets the delivery address (currently from a volunteer on telegram, later we'll use a captcha instead, and it will be `countries/address/<str:country_code>`)
6. We ask the user to make a screenshot of their basket to help the volunteers keep track of the supplies
7. We thank the user for helping 💙 💛