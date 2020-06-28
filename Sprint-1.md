# Goals (2020 June 29 - July 14)

- **[DONE]** Discuss initial schema designs
  - [CarSpace Must Haves Google Doc](https://docs.google.com/document/d/1w8tZ9h7K5fhv1PROvZ1ORWnJD98R3NNOZa9Cf_CSfBA/edit)
  - [db diagram](https://dbdiagram.io/d/5e25dc8a9e76504e0ef0758a)
- Setup required tools, hardware and deployment configs 
- Register and login via Google for users in the mobile app
- Admin login and be able to manage all registered users (not yet the partner users)

## Planned Work

### API

- [`API-#1`](https://app.gitkraken.com/glo/view/card/e6df4f3120964d6aadb3f8bd041d6174) Create endpoints for User CRUD operations

### Web Admin

- [`WEB-#1`](https://app.gitkraken.com/glo/view/card/825330331912423f8d52ffa7cd77b90e) Ability to view all users in the database displayed inside a table
- [`WEB-#2`](https://app.gitkraken.com/glo/view/card/8d2be5d739134039bfbb422957faacde) Ability to update user information
- [`WEB=#3`](https://app.gitkraken.com/glo/view/card/ffaa2e3b75b44b1d8fc21e5190632f7e) Ability to delete users
- [`WEB-#4`](https://app.gitkraken.com/glo/view/card/3ffa9d47a0c84c678b9bd2d52b17506b) Ability to search users

### Mobile

- [`MOB-#2`](https://app.gitkraken.com/glo/view/card/6c5d48ac8c574bcb9200289bf3087e89) Setup global data provider
- [`MOB-#3`](https://app.gitkraken.com/glo/view/card/02dc919de6324611af76a20eebf040ed) Get EULA from database and save in global data provider
- [`MOB-#6`](https://app.gitkraken.com/glo/view/card/7be61838506e43008235e6da279019fd) Layout terms and conditions
- [`MOB-#5`](https://app.gitkraken.com/glo/view/card/9ab53dc55b674211af4d5dcc300aca29) Accept or decline terms and conditions (EULA)
- [`MOB-#7`](https://app.gitkraken.com/glo/view/card/5ba83f1f5a724dbaa3e23647b54daeb8) After google sign-in, user information must be registered to CarSpace DB
- [`MOB-#1`](https://app.gitkraken.com/glo/view/card/3f8b96e996ef4f25aa8f9ac34e75feac) Setup geolocator stream
- [`MOB-#8`](https://app.gitkraken.com/glo/view/card/540f14cac4214b0895f89060fd9bc813) Display Google Maps as part of the home screen layout
- [`MOB-#10`](https://app.gitkraken.com/glo/view/card/7c5b00bfab4d44a3b9b2e9fecf4dbd70) Detect and display user's location in the map

### Deployment

- Setup a process for deploying the various apps.