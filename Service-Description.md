# Get Age Combo Service
GET /rest/agecombo
Return List of Combo model class
### Example
[{value: 1, text: Baby}, {value: 2, text: Toddler}]

# Get Gender Combo Service
GET /rest/gendercombo
Return List of Combo model class
### Example
[{value: 1, text: Female}, {value: 2, text: Male}]

# Get Toy Service
GET /rest/toy/{Id}
Return Toy model class
### Example
[{toyId: 1, name: Balance Training Bicycle, gender: Male, age: Toddler, price: 11.25, brand: SportsFun, qty: 20, toyImg: /img/1.jpg}]

# Search Toy Service
POST /rest/toy 
Using ToyCriteria model class to pass parameters
Return List of Toy model class
### Example
[{toyId: 1, name: Balance Training Bicycle, gender: Male, age: Toddler, price: 11.25, brand: SportsFun, qty: 20, toyImg: /img/1.jpg}, {toyId: 2, name: 43 Piece Dinner Set, gender: Female, age: Toddler, price: 14.50, brand: SportsFun, qty: 20, toyImg: /img/2.jpg}]