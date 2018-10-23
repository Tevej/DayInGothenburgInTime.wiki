# Do the design and implementation follow design principles?
* Does the project use a consistent coding style?
* * Yes, the files looks like they have a similar structure
* Is the code reusable?
* * The use of low cohesion, high coupling makes it more reusable
* * Partly:
* * * For example the file handling is in the model, which can be troublesome when you try to change file format to ex. XML
* * * However for example the components are very dynamic
* Is it easy to maintain?
* * Seems so, since it has a very easily understandable code structure (low cohesion and high coupling helps to make this happen)
* Can we easily add/remove functionality?
* * See reusability and maintainability 
* Are design patterns used?  
Yes, some obvious are:
* * Composite Pattern is used for the component structure
* * MVC is implemented (More on that later)
* * Observer Pattern (which helps lower dependencies)
# Is the code documented?
* Yes, the code is relatively self documented, via good naming and good functional decomposition and they also have a small explanation of what each class does
# Is the design modular? Are there any unnecessary dependencies?
* JavaFX is used in the model, which is generally a bad sign
* The model should probably not know that the files are saved in a specific file format (JSON)
# Does the code use proper abstractions?
* Yes. A good example is the components
# Is the code well tested?
* Yes, the tests are very smart and they cover most important methods. With both interaction tests and unit tests.
* However some parts of the model lacks tests, for example the editor class
# Are there any security problems, are there any performance issues?
* None that we could find
# Is the code easy to understand? Does it have an MVC structure, and is the model isolated from the other parts?
MODEL: 
+ Simple abstraction from IModel to abstract everything.
+ Storage: Quite Simple and easy to understand
+ Editor: Has a List of workspaces, manages workspaces and functionality to save workspaces
+ Workspace: A place to gather all components and work the application. 
#- Has a Camera to know where the user is looking (JAVAFX)
##- Uses Point2D, transform and one exception from JavaFX
##+ Not really view parts
##? Should the model know where the user is looking?
##- Has Zoom
#. Has functionality to create connections
#. Has one large Circuit which translates and transfer signals
## + Uses Composition pattern?
#. Connection Manager makes wires (which couples inputs and outputs)
#. Circuit has multiple components and wires, handles simulations and is the main part of the workspace.
#- Component tags?
#? Simulator updates the program and manages interval. (Holds threads which is quite deep down in the model) 
## ? They decide to put multiple threads into the model, one for each workspace, you could argue that you should put one workspace as the entire model and then have multiple instances of the model in the controller / view
#+ Specific Components are loaded dynamically into the game.
#- Storage has the responsibility to: Write to files, read files, serialize and deserialize to JSON
##- Could be set into for example 2 classes, where one handles read/write files and one (de)serializes JSON. File handling should probably be in the controller.


# JavaFX dialogs such as file chooser and optional is instantiated in the controller, this is a problem since for example the text on buttons and labels are set in the controller.