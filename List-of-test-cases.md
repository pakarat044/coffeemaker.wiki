| list of test cases | Name                   | Description                                                               |  ID |
| :---               | :---                   | :---                                                                      |:--- |
| 1                  | testAddRecipe1         | Test that only three recipes may be added to the CoffeeMaker.             |  2  |
| 2                  | testAddRecipe2         | Test that you can not add recipe that already have that name before.      |  2  |
| 3                  | testAddRecipe3         | Test that price must be an integer                                        |  2  |
| 4                  | testDeleteRecipe1      | Test that recipe deleted from the CoffeeMaker, if it have in CoffeeMaker  |  3  |
| 5                  | testDeleteRecipe2      | if user delete recipe from the CoffeeMaker but it not have in CoffeeMaker |  3  |
| 6                  | testDeleteRecipe3      | if user want to delete negative number of recipe from the CoffeeMaker     |  3  |
| 7                  | testEditRecipe1        | Test that after recipe is edited but recipe name may not be change.       |  4  |
| 8                  | testEditRecipe2        | Test that user want to edit negative recipe number.                       |  4  |
| 9                  | testAddInventory1      | Test adding coffee in the in the CoffeeMaker.                             |  5  |
| 10                 | testAddInventory2      | Test adding milk in the in the CoffeeMaker.                               |  5  |
| 11                 | testAddInventory3      | Test adding sugar in the in the CoffeeMaker.                              |  5  |
| 12                 | testAddInventory4      | Test adding chocolate in the in the CoffeeMaker.                          |  5  |
| 13                 | testCheckInventory     | After adding, in the inventory should be increases.                       |  6  |
| 14                 | testPurchaseBeverage1  | Test that The user selects a beverage and inserts an amount of money.     |  7  |
| 15                 | testPpurchaseBeverage2 | After user buy a beverage and inventory should decrease.                  |  7  |
| 16                 | testSetchocolate       | Test sets the negative number of chocolate units in the inventory.        |     |
| 17                 | testAddchocolate1      | Test add not the number of chocolate units in the inventory.              |     |
| 18                 | testAddchocolate2      | Test add the number less than 0 of chocolate units in the inventory.      |     |
| 19                 | testSetcoffee          | Test sets the negative number of coffee units in the inventory.           |     |
| 20                 | testAddcoffee1         | Test add not the number of coffee units in the inventory.                 |     |
| 21                 | testAddcoffee2         | Test add the number less than 0 of coffee units in the inventory.         |     |
| 22                 | testSetmilk            | Test sets the negative number of milk units in the inventory.             |     |
| 23                 | testAddmilk            | Test add not the number of milk units in the inventory.                   |     |
| 24                 | testSetsugar1          | Test sets the negative number of sugar units in the inventory.            |     |
| 25                 | testSetsugar2          | Test add not the number of sugar units in the inventory.                  |     |
| 26                 | testEnoughingredients1 | Test if there are enough coffee ingredients to make.                      |     |
| 27                 | testEnoughingredients2 | Test if there are enough milk ingredients to make.                        |     |
| 28                 | testEnoughingredients3 | Test if there are enough sugar ingredients to make.                       |     |
| 29        | testMockPurchaseBeverage1 | Test that The user selects a beverage and inserts an amount of money with mock. |     |
| 30        | testMockPurchaseBeverage2 | After user buy a beverage and inventory should decrease with mock.              |     |