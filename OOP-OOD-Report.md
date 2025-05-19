[Home](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-LukeC160694/wiki)

Both Object-Oriented Programming (OOP) and Object-Oriented Design (OOD) are important concepts in today’s world of software development. They help to structure software modularly and flexibly by focusing on objects and classes. This report explores the core principles of both OOP and OOD. 
 

Object-Oriented Programming Principles


The four core principles of OOP are:
 

1.	Encapsulation: This is when you can bundle together the data and methods into a class which allows the internal workings to be hidden as well as only exposing the necessary data through a controlled interface. This helps in reducing the complexity as well as protecting the integrity of the data. An example of this would be a banking application where the account class will have private balance fields that are accessible through public methods.


2.	Inheritance: this allows one class to take, or inherit, properties and behaviours from another, promoting code reuse and class organisation. Subclasses inherit from their superclasses, which offers unique properties and behaviours. An example of this is a Car class will inherit from a Vehicle class, gaining a speed attribute and accelerate method from doing this. 


3.	Polymorphism: this enables objects that are of different classes to be treated as objects of a common superclass. It allows one interface for a general class of actions, with the actual action determined by the object. There are two types of this, one is compile-time, this is method overloading, and another is runtime, this is method overriding. An example for this is having a Shape class, which has an abstract method “draw()” implemented differently by subclasses. Despite the differences, a list of shape objects can be iterated over and their “draw()” methods called polymorphically. 


4.	Abstraction: this is used to hide complex implementation details and exposes essential features also. It allows developers to focus on high-level concepts and avoid needless complexity. Abstraction is typically implemented through abstract classes or interfaces, where the implementation details are left to the subclasses. An example for this would be in a database management system, an abstract class or interface could be called “DatabasConnection”. This can be used for interacting with specific database types like MySQL or MongoDB. This allows users to work with the connection without having to know the underlying details. 


Object-Oriented Design Principles


OOD,(Object-Oriented Design), covers a wider area than OOP. OOD’s main focuses are on making sure code is more effectively organised as well as focusing on the codes structure. Some key points of this are:


1.	Single Responsibility Principle (SRP): A class should only change for one reason., meaning it should have only one responsibility or function. This helps promote maintainability and both readability and scalability. An example of this would be in an e-commerce application, an Order class might represent order data, while another class, named OrderProcessor, would handle just the order processing. This separation of concerns helps ensure that changes to processing logic don’t affect the order class, and vice versa. 


2.	Open/Closed Principle (OCP): for this, software entities should be open for extension but closed for modification. New functionality should be added through new code rather than modifying the existing code. This principle helps promote code modularity as well as maintainability. Classes should be open for extension but closed for modification to focus on their original purpose and help avoid breaking the functionality. This principle encourages code reuse and reduces the risk of bugs also. An example of this could be a payment processing system. Here a PaymentMethod class could be expanded upon to include different payment methods while also not needing user input to modify the original class. 


3.	Another is known as LSP, which is the Liskov Substitution Principle, this makes sure that objects that are of a superclass can be replaced by objects that are of a subclass without having an influence on the program’s correctness. By using this it allows derived classes to be used in place of their parent classes without impacting the functionality. For example, you could have a bird class that has a “fly()” method, if a penguin inherits from the bird class it should not also inherit the “fly()” method as penguins can’t fly, because of this it should override the method or just not inherit it altogether.


4.	Then you have Interface segregation principle, or ISP. This helps clients to not be forced and depend on unused interfaces. It promotes code reuse and helps to reduce the risk of bugs in the code. We can use the payment processing system as an example again. We can use a “PaymentMethod” class and extend upon it to include additional payment methods without the need to modify the original code. 


5.	Finally, there’s dependency inversion principle, or “DIP”, this helps to not make high level modules depend on low level modules while at the same time can and should depend on abstractions. In this case abstractions should not depend on the details instead the details should depend on the abstractions. This would help to promote a looser approach when it comes to the coupling of different system components. 


OOP is a powerful paradigm and helps to provide us with clear guidelines when it comes to structuring software for systems in a more maintainable way for the user. By following the principles explained earlier, developers can build more scalable and flexible software.  Web development is a great example for this. Here a CMS might use OOP to represent different types of content as objects, while each object will have its own properties and methods, thus making it easy to add new content or modify the already existing ones. 


Conclusion 


In conclusion, both OOP and OOD can offer helpful tools for software development and provide the environment that allows developers to create more maintainable, scalable and well-structured systems. If the main design principles are followed, those being single responsibility principle, Liskov substitution principle, interface principle, open/closed, and dependency inversion principle, then developers can more often ensure that the software will be better organised, easier to maintain, and be more extendable. This helps show how the practical applications of OOP in a real-world software development setting are quite vast, and the principles used still to this day help to form the foundation for modern software engineering. 
