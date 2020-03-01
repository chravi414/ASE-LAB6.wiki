Welcome to the ASE-LAB6 wiki!

We created a CRUD API to add the customer details like Id, name and email etc using Express and the yargs module which helps to build interactive command line tool options by passing arguments.

Installing Express & Yargs:
    npm install --save express
    npm install --save yargs

We created different methods for adding, fetching, updating and deleting a customer and the commands needed for this are configured using yargs command method.

1)	Fetching the Customers:

node ./index.js list

![](https://user-images.githubusercontent.com/47814502/75622994-9bb24000-5b6b-11ea-9c84-9f2882ee72d9.png)

2)	Adding a Customer:
Node ./index.js add -i 2 -n “Pavan Y” -e “pavan@gmail.com”
 
![](https://user-images.githubusercontent.com/47814502/75622995-9c4ad680-5b6b-11ea-828e-b2a88e521ce6.png)

3)	Fetching Single Customer:
Node ./index.js read -i 1

![](https://user-images.githubusercontent.com/47814502/75622997-9c4ad680-5b6b-11ea-94ba-c871c0b2ebae.png)
 

4)	Updating a Customer:
Node ./index.js update -i 2 -n “Pavan” -e pavany@gmail.com

![](https://user-images.githubusercontent.com/47814502/75622998-9ce36d00-5b6b-11ea-9b96-a0c0fbfdc3b5.png)

While updating a customer if  any one value of email or name is not provided, we will display a message to the user.

![](https://user-images.githubusercontent.com/47814502/75622999-9ce36d00-5b6b-11ea-87ba-9c66fceb321e.png)

If the user provides any id that does not exist we will display message that Customer not found.

![](https://user-images.githubusercontent.com/47814502/75623000-9ce36d00-5b6b-11ea-86fb-e4ba9137fd81.png)

5)	Removing the Customer:
Node ./index.js remove -i 2
 
![](https://user-images.githubusercontent.com/47814502/75623001-9d7c0380-5b6b-11ea-81da-fc698cf4730c.png)

If the id does not exist we display a message to user that Customer not found.

![](https://user-images.githubusercontent.com/47814502/75623002-9d7c0380-5b6b-11ea-922a-6b6b87438f8d.png)
 
