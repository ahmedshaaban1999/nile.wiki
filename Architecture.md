Nile is built on the microservices architecture. Every service has its own functionality but not its own database - some have but others share the same database -.

## The following services are the components of the website:

**Client**: The code of the website.

**Gateway**: Microservices are not supposed to know of the existence of each other. Any external resources that a service will need will be requested from the gateway through a HTTP request/response exchange.

**Authentication**: self explanatory. This is a separate service from the gateway even though they are highly coupled, this is mainly because the authentication process will not be changed as frequently as the gateway code.

**Accounts**: To create, update and delete users' profiles.

**Products**: To create, update and delete products.

**Display**: Return the products and offers to be displayed in the website.

**Checkout**: Handle the checkout and update the inventory of the products.


## The website uses two databases:  

**Users' DB**: Holds the users' emails, hashed passwords and credit cards numbers.

**Master DB**: Holds products' details, products' inventory and checkout orders.

This separation is for both security reasons and availability reasons. Not everyone who will browse the website has an account on it.