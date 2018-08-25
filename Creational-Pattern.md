### SFA BPO

* S: Singleton
* F: Factory
* A: Abstract Factory
* B: Builder
* P: Prototype
* O: Object Pooling

### 1. Singleton Pattern
A class is a designed in such a way that only one object of the class will exists per JVM.

### 2. Factory Pattern
It hides the object creation logic from the client which wants to use an Object.
![](https://github.com/deepak1410/DesignPattern/blob/master/Design_Pattern/images/factory_pattern_uml_diagram.jpg)

### 3. Abstract factory Pattern
It is one level higher than the factory pattern. This is used when the instances are categorized into different categories.

![](https://github.com/deepak1410/DesignPattern/blob/master/Design_Pattern/images/abstractfactory_pattern_uml_diagram.jpg)

### 4. Builder Design Pattern
It contains an abstract builder class which contains some abstract methods which are implemented by different concrete builder classes to construct an Object 

![](https://github.com/deepak1410/DesignPattern/blob/master/Design_Pattern/images/Builder%20Design%20Pattern.JPG)

### 5. Prototype Design Pattern
This design pattern is helpful when creating an object is a costly operation. It allows to create object using clone method from an existing object.  

![](https://github.com/deepak1410/DesignPattern/blob/master/Design_Pattern/images/Protoype-design-pattern.jpg)


### 6. Object-Pool Design Pattern
This design pattern is used when creation of new object is costly operation and having a limit on the number of objects is important for the application performance. 

Class Diagram:

![](https://github.com/deepak1410/DesignPattern/blob/master/Design_Pattern/images/Object_pool.jpg)  

Sequence Diagram:

![](https://github.com/deepak1410/DesignPattern/blob/master/Design_Pattern/images/object.pool_.borrow.sequence.diagram1.png)