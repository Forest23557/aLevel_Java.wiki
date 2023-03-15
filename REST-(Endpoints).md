# **Table of Contents**
1. [Create a car](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#create-a-car)
2. [Show a certain car](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#show-a-certain-car)
3. Update some information of a user
4. Delete a certain car from a certain order
5. Show all cars with an error
6. User wants to change his profile nevertheless he has no rights

## [Create a car](https://github.com/Forest23557/aLevel_Java/wiki/REST-(Endpoints)#table-of-contents)
* Method: POST,
* URL: https://www.car-shops.com/shop-1/1.0/car,
* URI: POST/shop-1/1.0/car,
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
