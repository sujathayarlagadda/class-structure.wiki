
What is a Class in PEGA |  PRPC ?
Class contains the rule by which objects behave. Define rules such as properties, activities, flows, HTML forms, etc. available to other subordinate classes. Classes are organized into a hierarchy in which lower classes inherit from upper classes. A class is an instance of a rule-obj-class rule.

Types Of Classes
Abstract Class
-An abstract class is a rule (an instance of the Rule-Obj-Class class) created to support the definition of rules in PRPC. Such rules can be inherited by subclasses of the abstract class.

-Any abstract class name in PRPC usually ends with the symbol ‘-‘, For example, Data-.Work- are abstract classes in PRPC. MyClass-

-Whenever we create a first abstract class it’s parent class should be @baseclass. For second abstract class, the parent class will be the first abstract class and so on.

-Abstract classes cannot be instantiated.

Concrete Class
-A Class that is not abstract is a concrete class. Concrete classes DO NOT end with a ‘-‘. MyClass

-Whenever we create a first concrete class its parent class should be ‘Work-‘. For second concrete class the parent class will be it’s class group.

What is Class Structure in [Pega](https://tekslate.com/pega-training) ?
Class Structure design is an integral part of every Pega application. Designing a scalable, extensible enterprise class structures from the beginning of your project will help avoid costly re-factoring. The enterprise class structure enables PRPC applications to co-exist with each other and with customer or Pega built frameworks.

The enterprise class structure is also the foundation for enterprise reuse. Asset reuse is integral to the long-term success of BPM within the organization, and ultimately, the reusability requirements drive the selection of your class hierarchy design.