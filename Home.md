### Api - Customer Address (**mos-customer-address-api**)
 
&nbsp;  
   
![Customer Address Api](https://github.com/user-attachments/assets/fdf9eb68-9765-4db5-bb10-5851ce3806fd)

&nbsp;

The Customer Address Api provides functionality for customer address data.

The endpoints available are:

* Get - **/customer-address/logged-in**, gets the customer addresses of the logged in user.  
* Get - **/customer-address/{id}**, gets the customer address based on id. 
* Post - **/customer-address/add**, add a customer  address.  
* Put - **/customer-address/update**, update a customer  address.  

Security is via jwt token.

The Customer Address Api is based on .NET 8, uses the MediatR design pattern and runs on a docker container.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure App Service.

The workflow that carries out the CI/CD also executes a Postman collection of tests on the deployed api.

### Customer Microservice Address Database Design

<img src="https://github.com/user-attachments/assets/1e008581-3709-40c8-b639-29009623fc73" width="60%"/>  

### Code

The code for **mos-customer-address-api** can be found at [code](https://github.com/HammerheadShark666/mos-customer-address-api)

