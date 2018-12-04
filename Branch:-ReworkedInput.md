# Overview
The ReworkedInput branch drastically changes the way input from the user is handled. The old implementation used Commands to set the character's State when Input was received. Commands have been removed completely from this branch for simplicity -- each State now implements its own controls and has the ability to set a different state to the player when necessary. The input loop will simply listen for key presses and pass them along to whatever state is currently set. Read on for a more in-depth explanation of the code in this branch.

# The Player
The player (game character) has 2 main scripts attached to it -- Player.cs and InputSystem.cs. 

### The Player Script
The Player Script is where initialization happens for the game character. Along with a few properties such as the player's movement speed and jump speed, the script contains references to the character's Animator and RigidBody. 

The script also has references to a State and a Dictionary of States. State is the current state of the game character (moving, jumping, idle, etc...). The Dictionary of States is a list of cached States that can be used to set the state of the character when necessary. The goal of this is to avoid creating a new State every time one is needed. It uses a StateType (simply an enum used solely for the purpose of the Dictionary keys) as the key, and a State as the value. 

The script's update method delegates its work to whichever State is currently set. The only call within the method is `State.Tick()`. The Tick() method of whichever State is currently set will be called. 

### The InputSystem Script
This script is pretty straightforward. It has its own update loop which constantly checks for input from the User and then calls the correct State method accordingly. Each State handles input on its own so there is never a call to a specific State, just calls to the character's currently set state. The States are set from within other states, so the InputSystem does not do any State setting. The only reference currently in this script is a reference to the Player script, which is set in the `Awake()` method. 

# How it Works
When the game starts, the Player.cs script's Start() method will run. This is where initialization for the character takes place. Here, we set our references to the player's Animator and CachedRigidBody. We also initialize the State Dictionary and set the initial State of the character to the IdleState. 

### The State Dictionary
The State [Dictionary](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=netframework-4.7.2) is simply a list of key/value pairs that are used to cache the States that the character will use. The character switches states a lot, so caching the states allows us to avoid creating a new State every time that happens. The initialization of the Dictionary looks like this:
```C#
        Dictionary<StateType, State> states = new Dictionary<StateType, State>();
        states[StateType.IDLE] = new IdleState();
        states[StateType.MOVE] = new MoveState();
        states[StateType.JUMP] = new JumpState();
```
This creates each state once and puts them into the Dictionary to be used later. The `StateType` is nothing more than an enum that is used only for the keys of the dictionary. So if at some point later on you wanted to get that `IdleState`, you would just call `player.states[StateType.IDLE]`.

A usage example would be when the IdleState class receives a move input from the User:
```C#
        public override void OnMovePressed(Player player, Direction direction)
        {
            base.OnMovePressed(player, direction);        
            //Set the new state and pass the button press along to it.
            player.State.SetState(player, player.states[StateType.MOVE]);
            player.State.OnMovePressed(player, direction);
        }
```

The character was in the `IdleState` when the InputSystem called its `OnMovePressed` method. We set the character's new state by getting the cached MoveState by calling `player.states[StateType.MOVE]`, then we pass the move along to the newly set `MoveState`.