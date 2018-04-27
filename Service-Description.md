# Get Age Combo Service
GET /rest/agecombo<BR>
Return List of Combo model class
### Example
[{value: 1, text: Baby}, {value: 2, text: Toddler}]

# Get Gender Combo Service
GET /rest/gendercombo<BR>
Return List of Combo model class
### Example
[{value: 1, text: Female}, {value: 2, text: Male}]

# Get Toy Service
GET /rest/toy/{Id}<BR>
Return Toy model class
### Example
[{toyId: 1, name: Balance Training Bicycle, gender: Male, age: Toddler, price: 11.25, brand: SportsFun, qty: 20, toyImg: /img/1.jpg}]

# Search Toy Service
POST /rest/toy<BR> 
Using ToyCriteria model class to pass parameters<BR>
Return List of Toy model class
### Example
[{toyId: 1, name: Balance Training Bicycle, gender: Male, age: Toddler, price: 11.25, brand: SportsFun, qty: 20, toyImg: /img/1.jpg}, {toyId: 2, name: 43 Piece Dinner Set, gender: Female, age: Toddler, price: 14.50, brand: SportsFun, qty: 20, toyImg: /img/2.jpg}]

# Get Cart Service
GET /rest/cart/{Id}<BR>
Return Cart model class
### Example
[{cartId: 1, subTotal: 14.25, shoppingFee: 50.00, total: 64.25, shoppingName: Steve Smith, addr1: 172 St Mary Road, addr2: Bergandi Hall, city: London, province: London, postcode: 40527, email: test@test.abc}]

# Create Cart Service
PUT /rest/cart<BR>
Return Cart model class
### Example
Similar to Get Cart Service

# View Cart Detail Service
GET /rest/cart/{Id}/detail<BR>
Return List of CartDetail model class of specified Cart Id
## Example
[{cartDetailId: 1, cartId: 1, toyId: 1, qty: 2, detailPrice: 22.50, name: Balance Training Bicycle, gender: Male, age: Toddler, price: 11.25, brand: SportsFun, stockQty: 20}, {cartDetailId: 2, cartId: 1, toyId: 1, qty: 1, detailPrice: 11.25, name: Balance Training Bicycle, gender: Male, age: Toddler, price: 11.25, brand: SportsFun, stockQty: 20}]