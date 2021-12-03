# App21-04: Stock Application (with console based UI)

## Java IDEs
This is the first app that has a user interface, and therefore does not need to use the BlueJ Object-Bench which is a unique feature of BlueJ.
Some students might like to switch to a professional Java IDE at this point.  The recommended IDE is IntelliJ, please read the [Java IDE wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/Java-IDEs) and use this [IntelliJ Template Repository](https://github.com/BNU-CO452/IJ-App214-stock/tree/master)

![IJ Image](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/IntelliJ_IDEA2.jpg)

## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the ProductList which contained a list of products that were being delivered and sold.

This application uses the **StockDemo**, **ProductList** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.  The StockDemo is used to provide test data in the form of a list of 10 products.  Please copy and paste those classes from App21-03-products into the App21-04-stock folder and then restart BlueJ if you are using it.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app215-stock/classes.jpg)

## Requirements
### "Running" a Java Program 
The application should be a standard Java Application with a **Program** class and a main() method which can be used without creating a Program object.
The main() method in the Program class should create a **StockApp** which can print out a simple heading with the name of the application and the author name (you) and a menu of choices for the user.  It should look something like what is shown below   
~~~java
public class Program
{
    private static StockApp app;
    
    public static void main(String[] args)
    {
        app = new StockApp();
        app.run();
    }
}
~~~
![Program Heading](https://github.com/BNU-CO452-Derek/BlueJ-Apps21/blob/main/app215-stock/menu.jpg) 
  
Most methods accessed by the user should include good, clear messages to the user (System.out.println), and any method should print out messages to the user that cover most of the simple mistakes a user could make.  Marks will be deducted for unclear or incomplete messages to the user.

### Basic Requirements - User Menu

The first feature that is required by the user is to be offered a menu of choices.  The user will enter their choice as a word, and in the first instance the menu can just offer the following choices:-
1. **Add** Product to Product List
2. **Remove** Product by ID
2. **Print** all the products 
3. **Quit** the application

### Main Requirements

Once the basic menu is working then extend the menu to offer the following additional features.  
You may want to use the **StockDemo** class to add more products to the stock to make testing easier.

1. **Remove** find a product by id and remove it from stock list.
2. **Buy** a quantity of product (between 1 and 10)
3. **Sell** a quantity of product (between 1 and 10)
4. **Print** all the products in stock
5. **Search** and print a list of products based on part of the product name
6. **Low Stock** print a list of products whose stock levels are low (between 1 and 5)
8. **Quit** the application     

### Advanced Requirements
1. **Re-Stock** Re-stock all the low stock items up to a set minimum level

## Program Design

### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app214-stock/Use%20Case%20Diagram.png)

### UML: Class Diagram (10 marks)

#### Visual Paradigm

![UML: Class Diagram](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app214-stock/Class%20Diagram.jpg)   
## Testing

### Black Box Testing (10 marks)

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Print products | "print" | 10 Products printed | 10 products were printed | The products were as defined in the StockDemo constructor |
| 02 | Quit App]] | "quit" | Application ends | The application exited | |
| 03 | Add Product | "add", new ID and name | Product added | A new product was added to the stock list. | |
| 04 | Add Product | "add", existing ID | Error Message | The error message "Product 'test' already exists in the stock list" | As shown when the stock list was printed. |
| 05 | Remove Product | "remove", existing ID | Product Removed | The existing product was removed from the stock list. | As shown when the stock list was printed. |
| 06 | Remove Product | "remove", non-existing ID | Error Message | The error message "Cannot remove product with ID 999 as it doesn't exist. | |
| 07 | Buy Product | "buy", id = 102, amount = 4 | Stock increased by 4 | The stock level of the product with ID 102 was increased by 4 | As shown when the stock list is printed. |
| 08 | Sell Product | "sell", id = 102, amount = 4 | Stock decreased by 4 | The stock level of the product with ID 102 was decreased by 4 | As show when the stock list is printed. |
| 09 | Search Products | "search", name = "S5" | Products that match "S5" | The program filtered the stock list and printed 1 product | This was the only product to contain "S5" in its title |
| 10 | Low stock Products | "stock", quantity = 5 | List of low stock products | The program filtered the stock list and printed the products under a quantity of 5 | Product 102 was bought with a quantity of 5 which was not shown in this list |
| 11 | Re-stock Products | "restock", quantity = 5 | List of products re-stocked | The program restocked the products with a quantity under 5 | The program outputted a message to the user for each product that was restocked |

[Tests 1 to 6.txt](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app214-stock/Tests%201%20-%206.txt)   
[Tests 7 to 11.txt](https://github.com/Josh-Sweeney/BlueJApps/blob/master/app214-stock/Tests%207%20-%2011.txt)   

## Evaluation (10  Marks)
1. An improvement would be to interface with a database instead of classes and objects so that data wouldn't be lost after quiting the program.
2. Products could be further categorised so that searching for products could be more effective by product type / category. 
3. The program could use a GUI instead of a CLI so that some users could use the program more easily. 
4. The only form of output is text on the program meaning notifications cannot be sent out if products fall under a certain quantity, for example. 
5. The program can only be used from one machine making it impossible for multiple users on different devices to use the program with the same data. 