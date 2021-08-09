[1] OOP, PPAD, UML - Object-Oriented Programming
=================================================

§ Object-Oriented 
-------------------------
 - __Object__ : An object represents an entity with a well-defined boundary and identity that encapsulates state and behavior.
   + state : object 의 상태. 
     * represented by attributes and relationship.
     * normally changes over time 
   + behavior : object 의 행위. 
     * represented by operation, method, and state machine.
     * modeled by the set of messages which it can respond to. 
   + Objects need to collaborate
     * each object is responsible for its own behavior and status.
     * No one object can carry out every responsibility on its own.
     * 모든 object 는 자기 자신의 behavior 과 status 에만 접근할 수 있기 때문에 object 간 소통하기 위해서는 collaboration, 즉 message passing 이 필요하다. 

 - __Class__ : A class is a description of a set of objects that share the same state and behavior. 
   + An object is an instance of a class. 
   + Attribute : A named property of a class that describes a range of values which instances of the property may hold.
   + Operation : the implementation of a service which can be requested from any object of the class to affect behavior. 

 - __Relationship between class and object__ : A class is an abstract definition of an object.
   + Objects are grouped into classes
   + An object is an instance of a class
    
   + Link: [Object_Oriented](https://www.csestack.org/object-oriented-concepts-java-example-code/, "OO Example") 
   + <img width="400" src="https://www.csestack.org/wp-content/uploads/2017/12/oops-class-concept-example.png" alt="object-oriented" title="OO Example"><br/>

 - __Message__ : A specification of a communication between objects. 
   + Conveying information with the expectation that activity will ensue.
   + One object asks another object to perform an operation. 

 - Quiz 01. Object 에 대한 다음의 설명 중 올바른 것은? 
   + object 는 state 와 behavior 중 하나를 가진다. 
   + object 의 state 는 시간이 지남에 따라 변하지 않는 상태를 의미한다.
   + object 의 behavior 는 정확하게 하나의 operation 에 의해서 표현된다. 
   + __~~state 정보가 모두 같더라도 두 objects 는 다른 objects 이다.~~__ 

 - Quiz 02. Class 에 대한 다음의 설명 중 올바르지 않은 것은?
   + __~~Class 는 다양한 속성 (Properties) 을 갖는 a set of objects 을 하나로 묶어주는 description 이다.~~__ 
     * 다양한 속성이 아니라 동일한 속성을 갖는다.
   + Class 는 object 에 대한 abstract definition 이다.
   + Object 는 class 의 한 instance 이다.
   + Class 는 objects 을 생성 (creation) 하는데 사용하는 일종의 틀 (template) 이다. 


§ Object-Oriented Principles
-------------------------------
 - __Abstraction__ 
   + "Any model that includes the most important, essential or distinguishing aspects of something while suppressing or ignoring less important, immaterial, or diversionary details. The result of removing distinctions emphasize commonalities." - Dictionary of Object Technology
   + Emphasizes relevant characteristics, but suppresses other characteristics.

 - __Encapsulation__
   + "Design, produce and describe software so that it can be easily used without knowing the details of how it works"
   + A.k.a. information hiding

 - __Inheritance__
   + "is a kind of", "is a" relationship
   + A way of organizing classes
   + Also known as generalization
   + Classes with properties in common can be grouped so that their common properties are only defined once. 

 - __Polymorphism__
   + The ability to hide many different implementation behind a single interface.
   + The same word or phrase can mean different things in different contexts
   + Example) In English, a bank can mean side of a river or a place to put money. 문맥 상 다른 의미로 해석

 - __Composition__
   + Object composition : "has a" relationship between objects
   + Defined dynamically at runtime by acquiring references to other objects.
   + Does not break encapsulation, because objects are accessed solely through interfaces.
   + Any compatible object can be replaced with another at runtime. 


< 사진 추가하기 > 


 

