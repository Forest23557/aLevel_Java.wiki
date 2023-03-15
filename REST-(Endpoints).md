![Untitled-1](https://user-images.githubusercontent.com/104914824/225436714-b7c2028e-7fe2-49c3-bd78-f38522d86cb6.png)
# **Table of Contents**
1. [Create a car](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#create-a-car)
2. [Show a certain car](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#show-a-certain-car)
3. [Update some information of a user](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#update-some-information-of-a-user)
4. [Delete a certain car from a certain order](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#delete-a-certain-car-from-a-certain-order)
5. [Show all cars with an error](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#show-all-cars-with-an-error)
6. [User wants to change his profile nevertheless he has no rights](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#user-wants-to-change-his-profile-nevertheless-he-has-no-rights)

## [Create a car](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#table-of-contents)
* Method: POST,
* URL: https://www.car-shops.com/1.0/shop-1/cars,
* Parameters: none,
* Body: 
> `{
> "manufacturer":"Audi",
> "color":"Black",
> "price":"25000"
> }`,
* Response:
> `{
> "id":"201aa6f6-7779-4819-abc3-496410f2a2cd",
> "manufacturer":"Audi",
> "color":"Black",
> "price":"25000"
> }`,
* Response status: 200 OK

## [Show a certain car](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#table-of-contents)
* Method: GET,
* URL: https://www.car-shops.com/1.0/shop-1/cars,
* Parameters: ?id=201aa6f6-7779-4819-abc3-496410f2a2cd,
* Body: none,
* Response:
> `{
> "id":"201aa6f6-7779-4819-abc3-496410f2a2cd",
> "manufacturer":"Audi",
> "color":"Black",
> "price":"25000"
> }`,
* Response status: 200 OK

## [Update some information of a user](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#table-of-contents)
* Method: PUT,
* URL: https://www.car-shops.com/1.0/shop-1/user/profile,
* Parameters: ?id=7b981eb2-aac1-4087-a847-b645c9571d5c,
* Body: 
> `{
> "email":"isaac10093@gmail.com",
> "age":"27",
> "birth date":"25.06.1995"
> }`,
* Response:
> `{
> "id":"7b981eb2-aac1-4087-a847-b645c9571d5c",
> "name":"Isaac",
> "surname":"Rodriguez",
> "email":"isaac10093@gmail.com",
> "age":"27",
> "birth date":"25.06.1995"
> }`,
* Response status: 200 OK

## [Delete a certain car from a certain order](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#table-of-contents)
* Method: DELETE,
* URL: https://www.car-shops.com/1.0/shop-1/cars,
* Parameters: ?id=201aa6f6-7779-4819-abc3-496410f2a2cd,
* Body: none,
* Response:
> `{
> "id":"201aa6f6-7779-4819-abc3-496410f2a2cd",
> "manufacturer":"Audi",
> "color":"Black",
> "price":"25000"
> }`,
* Response status: 200 OK

## [Show all cars with an error](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#table-of-contents)
* Method: GET,
* URL: https://www.car-shops.com/1.0/shop-1/cars,
* Parameters: none,
* Body: none,
* Response:
> `{}`,
* Response status: 502 Bad Gateway

## [User wants to change his profile nevertheless he has no rights](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#table-of-contents)
* Method: PUT,
* URL: https://www.car-shops.com/1.0/shop-1/user/profile,
* Parameters: ?id=7b981eb2-aac1-4087-a847-b645c9571d5c,
* Body: 
> `{
> "email":"isaac10093@gmail.com",
> "age":"27",
> "birth date":"25.06.1995"
> }`,
* Response:
> `{}`,
* Response status: 401 Unauthorized