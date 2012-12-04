
Understanding Model-View-Controller
==================

The Model-View-Controller pattern (MVC) was first [described](http://heim.ifi.uio.no/~trygver/1979/mvc-1/1979-05-MVC.pdf) at Xerox PARC by Trygve Reenskaug in 1979:

> MVC was conceived as a general solution to the problem of users controlling a large and complex data set. The hardest part was to hit upon good names for the different architectural components. Model-View-Editor was the first set. After long discussions, particularly with Adele Goldberg, we ended with the terms Model-View-Controller.

> <cite>[Trygve Reenskaug](http://heim.ifi.uio.no/~trygver/themes/mvc/mvc-index.html)</cite>

Since then it has become the central pattern of virtually every application framework from the desktop to the web to mobile. I've learned MVC from using frameworks such as Rails and Cocoa, but I never felt I fully understood it. I wanted to understand MVC better, so I went in search of answers. After considerably more effort than I expected, I think I found them. This page is my current, best understanding of what MVC is and why it matters.

What is MVC?
----
Let's start with a simple, visual definition.
### MVC is a pattern for taking a program...

![Monolithic Program](/images/mvc_decoupling_1.PNG)

### and pulling it apart it...
![Separating out roles](/images/mvc_decoupling_2.PNG)

### into three well-defined roles with well-defined relationships:
![Model-View-Controller (MVC)](/images/mvc_decoupling_3.PNG)

In general, there can be any number of model, view and controller modules. The communication channels between the modules has an intentional limitation, though: connections are only allowed between controllers and other modules. Non-controller modules should never talk directly to each other.

![Model-View-Controller (MVC)](/images/mvc_decoupling_4.PNG)

> NOTE: Advanced systems might use MVC hierarchically.

Now that we have a high-level idea of the structure of a MVC program, let's look at the three roles in detail.

### The Model Role

The model's job is to hide and protect the user's important data. This is the data the user might want to access in 10 years, the data that has real-world significance. The model draws a line between the data the user cares about preserving and the data that is temporary or can be re-generated from the model.

The model is the actual bytes and the structure of those bytes that encodes their meaning. The model is responsible for ensuring data integrity and consistency. Last, the model must provide efficient methods for querying and altering that data.

More than any other part of the system it is important to maintain a well defined API for the model. In order for the model to do its job properly, all methods of extracting and altering the data must be well defined, understood and enforced.

### The View Role

The view is the public face of a program. More than any other part, it will effect how the user *feels* about the system. The attributes that make a view great are as much determined by psychology and aesthetics as they are engineering and science. The view's primary job is to communicate the data to the user as effectively as possible. It's secondary job is to present and communicate to the user the interactive nature of the interface.

The view's modular boundary isolates all aesthetic concerns. All presentation assets, such as images, fonts, styles and layouts, belong in the view. The view code should only transform data into pixels. The view may have hooks for specifying which elements are to receive user inputs, but all input processing should be done in the controller. The focus of the view is letting the UX designer worry about how the data and interface are presented.

### The Controller Role

The controller's job is processing user inputs and coordinating the model and the view. Initially, it extracts information from the model, does some preliminary processing and hands it to the view to be presented. Then, it takes user inputs, validates them, performs alterations to the model on the user's behalf and updates the view.

The controller's modular boundary is not as well defined as the view's and the model's. The controller does everything the model and view don't do. However, its  structure is well defined by the system's use-cases. Controllers are structured around *how* the system will be used. They provide the glue between any number of views and any number of ways to extract and alter data from the model and align them to fulfill the user's requests.

### MVC Roles and Relationships Diagram

This diagram summerizes the definition of MVC, each of its roles and their relationships:

![Model-View-Controller Roles](/images/mvc_role_diagram.png)

Why use MVC?
---

With the roles of MVC defined, the next question is why do they matter. What are the benefits of MVC? How do we make use of MVC most effectivly to realize those benefits? 

These are three main benefits I have discovered.

### Separation of Concerns

> "The central idea behind MVC is code reusability and separation of concerns."

> <cite>[yiiframework.com](http://www.yiiframework.com/doc/guide/1.1/en/basics.best-practices)</cite>

MVC identifies <em>a very specific set of concerns</em> that are repeated in virtually every programming project:

MVC concerns by function:

* **Model:** safely and consistently store the data that matters to the user
* **View:** present all, a subset or summarization of the data to the user
* **Controller:** respond to user inputs and events, update the view and model appropriately

MVC concerns by expertise:

* **Model:** reliability, consistency and efficient queries, mutations and storage.
* **View:** graphic design, information presentation and UX
* **Controller:** expertise in the problem domain and coordinating the other concerns

MVC concerns by people:

* **Model:** Algorithm and Data Engineers
* **View:** Designers and Artists
* **Controller:** Experts in what the System needs to do

These are very different people. Sometimes we are forced to wear more than one of these hats, but ideally we would have different people responsible for each concern. MVC lets people with different expertise focus on what they do best.

### Managing Complexity and Mental Modes

MVC is an abstraction, and like many abstractions it adds complexity. However, like good abstractions, it helps compartmentalize complexity. MVC can dramatically reduce the amount of complexity in each part of the system.

MVC is a special case of the general concept of modularity. It is a surprisingly good first-pass for designing a system's modularity. But why? Why is it usually better than the alternatives? The core reason is the concerns MVC uses to define module boundaries are exceptionally well aligned with the real-world. 

The MVC concerns closely parallel how we learn and think and the kind of specialists society produces. The model reflects a highly analytical mindset whereas the view requires the most creative thinking. The controller is the most political. It must balance the needs of many conflicting concerns.

MVC is a good modularization for so many systems because the analytical work of the system can be done while ignoring everything else. The creative, intuitive and emotional work is best done without worrying about analytical concerns, and the only sane way to make sure every component's needs get met is to ignore the *details* of how they get done and instead focus on the whole picture. Good MVC design not only modularizes the code but also our mental modes for working on the code.

### Couping & Evolution


Perhaps the most important aspect of MVC concerns the long term maintainability of code. MVC decouples the system's three main components allowing them to evolve independently.

In a monolithic system there are many opportunities for coupling artifacts. Changes to the visual layout, data-hiding or visual encoding can effect data on disk. They can even break backward compatibility. In the other direction, changes in how data is stored such as adding or removing fields, or restructuring for increased reliability, consistency or efficiency could break views or be exposed directly to the end user. Not only do changes anywhere in the system potentially effect all other parts of the system, but because of those large scale implications, in large projects any number of people may need to be consulted before proceeding.

MVC creates a strongly decoupled system. By minimizing the interface between each part and making sure each concern is handled by the right component, most changes only effect the component being changed. Decoupled views, for example, can change their presentation and even present new slices and summations of the data with no change to the model and little change to the controller.

Decoupling the model allows all kinds of changes to be made without touching the controllers or views. It is nearly trivial to maintain backward compatibility when changing a file format: make two models, one for each version. It is much easier to add or remove information from the model. Placing all model related code behind a well defined API allows you do make powerful changes to the performance of the model such as adding indexes for accelerated queries.

Sometimes it is impossible to make changes in a monolithic system that are trivial in a well modularized MVC system. Decoupling allows changes which were previously impossible and increases programmer productivity. The model, view and controller can evolve much faster independently than they could as a monolithic whole.

An Alternative Description
---

Many great people have contributed to MVC over the past 30+ years. Apple has been a strong proponent of MVC design for at least 15 years since the introduction of OSX. The modern Macintosh operating system is based strongly on Objective-C which in turn is a marriage of C and SmallTalk. Since MVC was the "SmallTalk way", it's only natural for OSX to follow. Apple has a nice description of MVC in their documentation:

> The Model-View-Controller design pattern (MVC) is quite old. Variations of it have been around at least since the early days of Smalltalk. It is a high-level pattern in that it concerns itself with the global architecture of an application and classifies objects according to the general roles they play in an application. It is also a compound pattern in that it comprises several, more elemental patterns.

> Object-oriented programs benefit in several ways by adapting the MVC design pattern for their designs. Many objects in these programs tend to be more reusable and their interfaces tend to be better defined. The programs overall are more adaptable to changing requirements - in other words, they are more easily extensible than programs that are not based on MVC.

> <cite>[Objective-C & Cocoa Documentation](https://developer.apple.com/library/ios/#documentation/general/conceptual/CocoaEncyclopedia/Model-View-Controller/Model-View-Controller.html)

## The Key Things to Remember About MVC


The question is not *if* you should modularize your system but *how*. Model-View-Controller is an excellent first pass. If you are programming in an object-oriented language you almost certainly should be using it. 

The gospel of MVC as I've come to understand it comes down to three carefully chosen definitions with three key benefits:

### Definitions of MVC


* **Model:** The methods to consistently store, querying and altering the system's important data
* **View:** A set of static assets and minimal methods for communicating data to the user or computer client
* **Controller:** The methods for receiving, interpreting, validating and responding to user inputs and other external events

### Benefits of MVC

1. MVC allows data-engineers, UX designers and system experts focus on what they do best.
2. MVC is an excellent way to compartmentalize complexity and isolate mental modes.
3. The model, view and controller can evolve much faster independently than they could as a monolithic whole.

(c) Shane Brinkman-Davis, December 2012
