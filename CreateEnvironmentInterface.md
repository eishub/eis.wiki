## Create Environment Interface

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

### Step 6: Create Controllable Entities

