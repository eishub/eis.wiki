## Creating your own Environment Interface
This section describes how you can create up a new EIS environment interface from scratch, using GIT, maven and Eclipse.
The main goal is to get a java project that has the latest eis.jar in its dependencies, and to implement the EnvironmentInterfaceStandard interface. We recommend to use the eis.eis2java interface that uses annotations to handle percept and action calls.

### Step 4: Create EIS Interface Package
We now will create a package within our project that contains all classes for the interface. It might be useful to choose the name of the package in such a way that it is clear that it contains the interface classes. Within this package we will create the 'main' class of the interface, and several classes for controllable entities. For instance we could name the package for the Hanoi interface `hanoiei`.

### Step 5: Create Environment Interface
Within the package (created in Step 4) we now create a new file. This file will be the main class of the interface. Preferably name it in such a way that it's clear that it's the main file. In the case of the Hanoi game we have named it `HanoiInterface`. This class will implement all required functionalities for the Environment Interface.

First make sure that the class `HanoiInterface` extends `AbstractEnvironment`. Your class should be looking something like this;

>     package <name_of_package>;
>     
>     // Imports, etc.
>
>     /**
>      * Provides an interface to the Hanoi Tower game.
>      *
>      * @author <Name here>
>      */
>     public class HanoiInterface extends AbstractEnvironment {
>         // Methods and stuff go here.
>     }

#### The first methods to implement
Now we need to implement a couple of methods; `init`, `reset`, `kill`. These methods control the actual Environment. `init` is used to start the Interface for the first time. It should perform all actions required to set=up an environment, and register the entities to it. `reset` should reset the environment to a start-state (think of resetting a level in a game). At last, there's the `kill` method which handles the killing of the interface. We will illustrate the use of these methods using the Hanoi interface.

>     public void init(Map<String, Parameter> parameters) throws ManagementException {
>         // Prepare the game.
>         reset(parameters);
> 
>         // Try creating and registering an entity.
>         try {
>             registerEntity("entity", new Entity(game));
>         } catch (EntityException e) {
>             throw new ManagementException("Could not create an entity", e);
>         }
>     }

What happens here is that the `reset` method is called from within the `init` method. Since we simply want Hanoi to get to its starting position, we can call `reset` to achieve that. After that the game is in its starting position, we assign an entity named `entity` to the interface. We do this by creating a new `Entity` instance, which models a controllable entity (more about this in Step 6).

>     public void reset(Map<String, Parameter> parameters)
>            throws ManagementException {
> 
>         // Build the world based on the provided parameters.
>         List<Integerstart = new ArrayList<Integer>();
>         Parameter p = parameters.get("discs");
> 
>         // Prepare game initialisation data.
>
>         // ... [Parameters are being processed here, see the original file].
> 
>         // Instantiate the game.
>         if (game == null) {
>             game = new Towers("Hanoi Towers Game", start);
>         } else {
>             game.reset(start);
>         }
> 
>         // Make the game-window visible.
>         game.setVisible(true);
> 
>         setState(EnvironmentState.PAUSED);
>     }

The `reset` function reads out the Parameters, which might influence the setup of the game. For the sake of clarity, we've left that specific part out from the guide (you can see it in the Hanoi repository). After everything is set, the data is passed to the constructor of the game (a new instance of `Tower` is made).

**NB:** Please note how the new `Towers` instance is being assigned to a private variable called `game`. This allows the interface to easily perform actions within the game instance. 

**Caution: It's important to set the state of the Environment to PAUSED at the end, the environment should not yet start before the Observers have been attached. Whenever the environment starts too soon, errors might occur.**

Another important method is the `kill` method; this method handles the event in which the Interface must be killed. This can be exiting the game, a click on the kill button in the IDE running the Interface, etc. In this method you most likely want to take care of closing the (optional) GUI, and closing down all other elements of the environment. An example is shown below (for the Hanoi game);

>     @Override
>     public void kill() throws ManagementException {
>         if (game != null) {
>             game.removeAll();
>             gui = null;
>             game = null;
>         }
>         setState(EnvironmentState.KILLED);
>     }

The most important step here is to set the state of the Environment to killed. This should be the last action to execute. Close the GUI / environment before setting the state to killed.

#### Additional methods to implement
Since we're extending `AbstractEnvironment` we need to implement two additional methods; `isSupportedByEnvironment` and `isSupportedByType`. These two methods can (for example) be implemented as following;

>     /**
>      * Returns true if the action is supported by the environment.
>      *
>      * @return true if the action is supported by the environment
>      */
>     @Override
>     protected boolean isSupportedByEnvironment(Action action) {
>         if (action.getName().equals("move") && action.getParameters().size() == 2) {
>             return true;
>         }
>         if (...) {
>             return true;
>         }
>         return false;
>     }

Basically what this method does, is defining what actions are supported within the Environment. In other words; it defines whether triggering a specific action (for instance, `move`) could be understood (and executed) by the environment. In the case of this example, we can see that we have one action specified, named `move`. We also see that there's another check on the size of the Parameters. This way it is ensured that upon execution of `move`, two Parameters are present.

*Please note: it's not required to use the same structure as in the example. Main points is to return `true` whenever an `Action` is supported, and false otherwise.* 

The last method is `isSupportedByType`. In the case of Hanoi, this simply returns the result of the `isSupportedByEnvironment` method. However, there might be situations in which the type of an Entity determines the availability of an Action. An example is given below (from the carriage environment on eishub);

>     @Override
>     public boolean isSupportedByType(Action action, String type) {
>         if (type.equals("robot") &&  action.getName().equals("push")) {
>             return true;
>         }
>         if (...) {
>             return true;
>         }
>         return false;
>     }

### Step 6: Create Controllable Entities

Now that the main part of the Interface stands, we want to model one or more controllable Entities. To let the Interface know what can be done by these Entities, and what they perceive, we need to implement some methods.

We start by creating a new class for the Entity, we will name it `Entity` but another name is fine as well. Especially when having multiple (different) entities it might be useful to use other names.

>     public class Entity {
>         private Towers game;
>
>         public Entity(Towers game) { this.game = game; }
>
>         ... Percepts and Actions here ...
>     }

We pass the environment instance to the Entity, (seen before in step 5) so that we can easily call the methods that are available within the environment.

#### Percepts
Now we need to define what information can be send / perceived from the environment. This information will become available to your agent platform through Percepts.
>     @AsPercept(name = "disc", multiplePercepts = true, multipleArguments = true)
>     public List<List<Integer>> discs() {
>         List<List<Integer>> discs = new ArrayList<~>();
>         
>         if (game.getPins() != null) {
>             for (Drawable.Disc disc : game.getPins()) {
>                 while (disc != null) {
>                     // Add information to the lists.
>                 }
>             }
>         }
>
>         return discs;
>     }

The example above collects all data from the current discs in the Hanoi environment. By using the `@AsPercept` annotation, the interface knows that this method will generate Percepts for the agent side. The annotation takes a couple of arguments;

- `name`: the name of the percept.
- `multiplePercepts`: indicating whether this percept consists out of multiple (separate) percepts, or a single percept. 
- `multipleArguments`: indicating whether this percept has multiple arguments in it.

A percept can return several types of data. Most standard Java types are supported, like `int`, `String`, `float`, etc. If they're not supported you can add support for them manually. An example of a really simple percept is shown below;

>     @AsPercept(name = "pins")
>     public int pins() { return game.getPins().length; }

#### Actions
In a similar way we define the actions available to the agents. Actions can change the state of the Environment.
>     @AsAction(name = "move")
>     public void moveDisc(int disc, int to) {
>
>         // Perform checks..
>
>         // Execute actual command.
>         game.moveDisc(disc, to);
>     }

The `name` attribute within the annotation defines the name of the action as it is available to the agents. The parameters of the method define what information should be provided in order to perform the action. Make sure to check for all possible conditions (invalid parameters etc.) in order to avoid Exceptions.

[Next](CreateJar) // [Outline](HowToGuide)