# EISifying an Environment

Implementing an EIS interface for an environment is called **EISifying** (pronounce as: _ahys-uh-fahy_). EIS provides a specific set of methods that facilitate the interaction of a software agent with an environment, each of which needs to be implemented in order to make sure that an environment is EIS-enabled. Releases of EIS also provide a **default implementation**. Although you do not need to use it, we advise you to do so. It makes life a lot easier. The specification of actions and percepts in the EIS interface can be done using **annotations** since EIS v0.3, using the EIS2Java package that has been integrated into this release.

This page provides an implementation guide for EISifying an environment. If you use EIS, we ask you to **contribute your environment to eishub** so others can use your work as well. You can develop your EIS interface in a dedicated repository on eishub that we can make available for you; please contact @eishub/the-eis-team if you have any questions.

***

**Notes**:

1. The guide below applies to EIS v0.2 and does not yet make use of the annotations feature. We still need to update it to v0.3, but the guide below can be used with v0.3 as well. _When using EIS v0.3 the preferred approach is to extend `AbstractEnvironment` instead of `EIDefaultImpl`. See for an example of how to use EIS2Java the [BWEnvironment class](https://github.com/eishub/blocksworld/blob/master/src/main/java/nl/tudelft/blocksworld/BWEnvironment.java) on eishub._

2. The guidelines below are not intended to replace the EIS Guide available on the [release page](https://github.com/eishub/eis/releases). The EIS Guide provides useful guidelines and detailed information about, e.g., generating EIS exceptions.

3. Below, we assume that the code base for the environment is written in Java; if that is not the case, the environment needs to be wrapped. 

***

## Get the Environment Interface Jar

For developing an interface for your environment, you need the interface. You can find releases of the interface [here](https://github.com/eishub/eis/releases) or in [the maven repository on eishub](https://github.com/eishub/mvn-repo/tree/master/eishub/eis). Add the jar as a dependency to your environment project.

## Creating the `EnvironmentInterface` class

The first step is to create a class called `EnvironmentInterface` that extends `EIDefaultImpl` as follows. Of course, you can change the name of this class if you like; but remember to also then modify `EnvironmentInterface` whenever you copy code snippets listed below.

Insert the following code into the `EnvironmentInterface` class:

    import eis.*;

    public class EnvironmentInterface extends EIDefaultImpl [implements XXX] {

        variables ...
        
        constructor ...

        /* Support functions */
        ...

        /* EIS v0.3 interface functions */
        ...

    }

The variables refer to private variables of the interface that typically manage parts of the environment. The constructor of the interface can perform part of the setup of an environment depending on the environment.

**Note**: The constructor can set up part of the environment but should not call the `setState` method of EIS. If you call `setState` in the constructor, the selected state will not be passed properly to the listeners of an agent platform because these can be subscribed to the environment only after it has been constructed. Setting the state of the environment should be done by means of the `init` method.


## Percepts

The implementation of the `getAllPerceptsFromEntity(String entity)` method requires the construction of percepts. An EIS percept can be constructed as follows: `new Percept(<predicate-name>, <par1>, ...)` where `<par1>` etc. can be an EIS `Numeral`, `Identier`, `Function`, or `ParameterList`. For example,

    new Percept("on", new Identifier("a"), new Identifier("b"))

creates a percept `on(a,b)`.

**Notes**:
 * EIS identifiers can return any string. As in various knowledge representation technologies certain subsets of strings have different meanings, we have to perform special operations to allow for various values returned by Identifier. For example, in Prolog any string that starts with an upper case is considered to be a variable; to convert this into a string in Prolog we have to put quotes around the value of the identifier. Often this is not what you want, and we therefore mention here that it is often useful to convert string values such that they start with lower case using the `toLowerCase()` method.
 * When using EIS types, the method `getValue()` should be called to obtain the associated value for a basic type, i.e. for an `Identifier` a string is returned, and for `Numeral` the Java type `Number` is returned. For `Function` use the methods `getName()` to get the name of the function (a String), and `getParameters()` to retrieve a linked list of parameters. Finally, for `ParameterList` use the method `iterator()` to iterate over the parameters in the list. Whatever you do, do not use the `toString()` or `toProlog()` methods to implement e.g. action methods for actions associated with the environment nor in other methods, except when you need to display XML (`toString()`) or Prolog (`toProlog()`) output on a screen.

## The `getState` Method
You must call `setState(EnvironmentState.XX)` to switch to another running state. Failure to do so may cause an agent platform to assume that an environment is in a different state than it actually is.

In some environments the environment state can only be polled, but no event/notification occurs when the state changes. In order to make such an environment work with an agent platform, you will have to modify the environment code. Overriding `getState()` to do the polling will not work as an agent platform that does not poll the state only reacts to state change events.

## Actions

EIS v0.3 expects to receive a call `performEntityAction(entity, action)` if an agent wants to perform an action. It is up to the interface implementation to handle this request to perform an action. The `performEntityAction` method must return a `Percept`. Percepts may be used to return information that is obtained as a result of performing the action.

In case an environment specifies quite a few actions, we recommend to introduce an enumeration for the set of actions. For example, for the Wumpus Environment _TODO: ADD LINK; WILL BE MOVED TO EISHUB SOON_

    enum WumpusAction {
        FORWARD, GRAB, SHOOT, CLIMB, TURN, UNKNOWN;
        static WumpusAction toKey(String act) {
            try {
                return valueOf(act.toUpperCase());
            } catch (Exception ex) {
                return UNKNOWN;
            }
        }
    }

This allows for a simple implementation of the `performEntityAction` method for the Wumpus environment:

    protected Percept performEntityAction(String entity, Action action) throws ActException {
        try {
            switch (WumpusAction.toKey(action.getName()) {
            case CLIMB: 
            ....
            break;
            ...
            }
        } catch (RuntimeException e) {
        .. see below..
        }
    }

Along with this, you have to supply a few extra methods: `isSupportedByEntity(action,entity)`, `isSupportedByEnvironment(action)` and `isSupportedByType(action,type)`.

For the Wumpus environment, for example, we use:

    @Override
    protected boolean isSupportedByEntity(Action action, String entity) {
        return WumpusAction.toKey(action.getName()) != WumpusAction.UNKNOWN;
    }

Another example could look like:

    @Override  
    protected boolean isSupportedByEnvironment(Action action) {
        ....
        case TALK:
           return airpressure() > 0;
        ....
    }
 
    @Override
    protected boolean isSupportedByType(Action action, String type) {
        ....
        case WALK:
            return number_of_legs() > 0;
    }

### Throwing Exceptions from `performEntityAction`

`performEntityAction` expects you to take special care of exceptions.

1. Do not throw any `RuntimeException` (eg, `NullpointerException`, `ThreadDeathException`, etc), because otherwise EIS will throw an `AssertionError`. Therefore catch all `RuntimeExceptions` with this wrapper

    performEntityAction() {
        try {
            ....
        } catch (RuntimeException e) {
            throw new ActException(ActException.FAILURE,
		"internal error while executing action "
		+ action.toProlog(), e);
        }
    }

2. When you throw `ActException()`, make sure you set type="FAILURE". Any other value will cause EIS to throw another `Exception`. 

Normally, RuntimeExceptions are rare and do not deserve special attention. However RuntimeExceptions are likely to occur during takedown of the environment, particularly when the user kills the environment hard with its close button.

## Environment management functionality

You need to `@Override` the `start()`, `pause()`, `kill()` and `init()` methods. Keep in mind that a GUI for the environment itself may also provide buttons for starting/running, pausing, terminating/killing, and/or initializing. The following code takes this into account:

    ...
    /* support functions */
    ...

    void doPause() {
        ...
        setState(EnvironmentState.PAUSED);
    }
    ...
    /* EIS 0.3 interface functions */
    ...
    /**
     * {@inheritDoc}
     */

    @Override
    public void pause() throws ManagementException {
        doPause();
    }
    ...

Events like pausing and starting an environment can also be generated because of user interaction with an environment, it is important to ensure these events are generated whenever the environment is actually started, paused, or e.g. killed. Only in this case an agent platform is able to correctly report the status of the environment. The code above deals with this by calling the function `doPause()` in the `setState` method. The `doPause()` method is assumed to do everything needed to pause the environment, whether pausing is triggered via EIS method calls or via user interaction with buttons on the environment's GUI.

## Environment Initialization

The `init` method takes a set of key-value pairs. EIS enforces the initialization to contain a list of key-value pairs where

 * a key is a `String`
 * a value can be any `eis.iilang.Parameter`.

We recommend to define an `InitKey` enumeration, like this:

    enum InitKey {
        FILE, UNKNOWN;
        static InitKey toKey(String key) {
            try {
                return valueOf(key.toUpperCase());
	    } catch (Exception ex) {
	        return UNKNOWN;
	    }
	}
    }

and use this code fragment to determine how to unwrap the keys in the `init()` method

    switch (InitKey.toKey(key)) {
    case FILE:
        if (!(p instanceof Identifier)) {
	    throw new ManagementException("...")
	.....
	break;
	default:
	    throw new ManagementException("Init key " + key + " unknown.");
    }

### Parsing EIS Parameters

We advise that you use the following syntax for EIS Parameters (`Identifier`, `Numeral`, `Function`, `ParameterList`):
For the Numeral, we roughly followed the Java Double convention and the recommended
regular expression for it (see [http://java.sun.com/j2se/1.5.0/docs/api]). The differences with
Java Double specifications are:
 * we do not accept the "NaN", "Infinity".
 * we do not accept the float and double suffixes.
 * Optional leading "whitespace" is not accepted.
 * Hexadecimal notation is not accepted.

Note the "ANYTHING NOT alternatives" notation which means that any terminal not equal to one of given alternatives is acceptable. '\n' is the newline character. '\r' is the carriage return character.

    Parameter ::= Identifier | Numeral | Function | ParameterList
    parameters ::= Parameter ["," parameters]

    Identifier ::= ID | path 
    ID ::= ("a".."z"|"A".."Z"|"_") {"a".."z"|"A".."Z"|"_"|"0".."9"}
    path ::= '"' {ANYTHING NOT '\n' | '\r' | '"' } '"'

    Numeral ::= ( ["+" | "-"] digits '.'? digits? exp? ) | ( '.' digits exp? ) 
    exp ::= ("e" | "E") ["+" | "-"] digits
    digit ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
    digits ::= digit {digit}

    Function ::= ID "(" parameters ")"

    ParameterList ::= "[" [parameters] "]"

When a path is converted into an `Identifier`, the initial and final double quote (") are removed. `Numerals` are attempted to parse with the Java `Integer.valueOf()` parser. If that succeeds the `Numeral` is set to the parsed integer. Otherwise the `Numeral` is parsed using `Double.valueOf()`. _TODO: SEEMS WE HAVE AN ISSUE HERE WE SHOULD LOOK AT_

### Typical initialization sequence
Most environments offer a panel to adjust all kind of settings, like the number of floors and cars (entities), properties of a car, simulation speed, etc. This typically results in the following mechanism:
 * The `init` method passes the _preferred_ values to the environment.
 * The environment stores the values.
 * The environment then checks if the `init` method provided _all_ values. If so, it proceeds with environment initialization; otherwise, the environment fetches default values for the missing settings.
 * The environment performs the initialization. It also creates the entities in the environment and sets up necessary connections.
 * By default, it is advised to start an environment in _paused_ mode.
 
### Register Entities

Whenever an entity such as a bot in a game or gripper in, e.g., the Blocks World, is made available by the environment, this entity must be **registered**! You can use the following code to do so:

    try {
	this.addEntity(<INSERT AN ENTITY NAME HERE>);
    } catch (EntityException e) {
        ....
    }

## Release Version of EIS

The method `requiredVersion` should be implemented as follows (assuming that EIS v0.3 is used):

    public String requiredVersion() {
	return "0.3";
    }

## Environment Name

Implement the `toString` method to ensure the proper name is provided for your environment.

    /**
     * Provides name of the environment.
     * 
     * @return name of the environment.
     */
    @Override
    public String toString() {
	return "<PROVIDE ENVIRONMENT NAME HERE>";
    }

## Terminating an Environment

An environment can typically be terminated in a number of different ways:

1. A user can close the environment GUI (which sometimes means the environment itself should be terminated as well).

2. A user can press or select a Quit button or menu item provided in the environment GUI.

3. The agent platform can request termination using the `kill()` method.

Also, don't forget to think about cases where the environment may crash for some reason. You cannot always rely on a neat termination...