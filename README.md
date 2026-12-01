# Customizing Coffee Orders

A popular coffee shop, **Brewtiful**, needs a flexible system to calculate the total cost and list the ingredients of customized coffee orders. Customers can select a base coffee and add any combination of toppings or flavor shots.

### Key Requirements

* **Core Component:** A basic coffee (such as Espresso or Black Coffee) with a set base price.
* **Dynamic Enhancements:** Toppings and flavor shots—including Milk, Sugar, Caramel Syrup, and Whipped Cream—must be applied dynamically on top of the base drink.
* **Combinability:** Customers must be able to layer multiple additions together in any order (for example, an Espresso with Milk and Caramel Syrup).
* **Interface Consistency:** All components (both base coffees and additions) must share a common interface so additions can seamlessly wrap either the base coffee or other additions.

---

### Implementation Structure

#### 1. The Component Interface

Defines the shared operations for both the base beverage and its decorators.

* **Interface:** `Coffee`
* **Operations:**
* `getDescription()` — returns the list of ingredients.
* `getCost()` — returns the total price.



#### 2. The Concrete Component

Represents the original, standalone coffee object that will be decorated.

* **Class:** `BlackCoffee` (implements `Coffee`)
* **Implementation:**
* `getDescription()` — returns `"Black Coffee"`
* `getCost()` — returns `₱100.00`



#### 3. The Decorator Abstraction

Ensures all decorator classes implement the `Coffee` interface while maintaining a reference to the wrapped `Coffee` object.

* **Abstract Class:** `CoffeeDecorator` (implements `Coffee`)
* **Implementation:** Holds a private `Coffee` reference initialized via a constructor or setter. Its methods delegate calls to the wrapped object before appending their own enhancements.

#### 4. The Concrete Decorators

Extend the base functionality by appending specific ingredients and costs to the wrapped `Coffee` object.

* **Class:** `Milk` (extends `CoffeeDecorator`)
* `getDescription()` — returns `wrappedCoffee.getDescription() + ", Milk"`
* `getCost()` — returns `wrappedCoffee.getCost() + ₱25.00`


* **Class:** `CaramelSyrup` (extends `CoffeeDecorator`)
* `getDescription()` — returns `wrappedCoffee.getDescription() + ", Caramel Syrup"`
* `getCost()` — returns `wrappedCoffee.getCost() + ₱40.00`


### UML
<img width="1313" height="581" alt="image" src="https://github.com/user-attachments/assets/9db15b9e-8fce-4f53-b618-68a7d122fa03" />
