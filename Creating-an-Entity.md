## Step 6: Create Controllable Entities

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

### Percepts
Now we need to define what information can be send / perceived from the environment. This information will become available to your agent platform through Percepts.
>     @AsPercept(name = "disc", multiplePercepts = true, multipleArguments = true, filter = Filter.Type.ALWAYS)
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
- 'filter': indicating the filter type for this percept.

A percept can return several types of data. Most standard Java types are supported, like `int`, `String`, `float`, etc. If they're not supported you can add support for them manually. An example of a really simple percept is shown below;

>     @AsPercept(name = "pins")
>     public int pins() { return game.getPins().length; }

#### filter types
All percepts can get a filter. The primary use of a percept filter is to reduce the amount of percepts that the agent receives. Particularly, to filter out percepts that stay the same over long periods of time. The following filter types are available:

 * **ALWAYS**: Return all percepts always. This is the default filter setting of percepts.
 * **ONCE**: Return all percepts only the first time that the agent asks for its percepts.
 * **ON_CHANGE**: Return only the percepts if something in the percepts changed. Return an empty list if nothing changed
 * **ON_CHANGE_NEG**: Return only the newly appeared percepts, plus not(p) for all percepts that disappeared.

### Actions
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