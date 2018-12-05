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

### States
The `State` class is an abstract class that every state extends. It implements 2 interfaces -- `IState` and `IInputHandler`. `IState` currently contains 4 methods that `State` must implement:
```C#
    void OnStateEnter(Player player);
    void OnStateExit(Player player);
    void SetState(Player player, State state);
    void Tick(Player player);
```

Every character state that extends `State` **must** implement the `Tick()` method. The other 3 may or may not need to be implemented. Use those as you see fit (Usually the `OnStateEnter()` method is needed). Most of these method bodies are empty in `State.cs` so calling the super (or base) method when you override them usually isn't necessary, however there is one exception:

```C#
    public virtual void SetState(Player player, State state)
    {
        player.State.OnStateExit(player);
        player.State = state;
        player.State.OnStateEnter(player);
    }
```

What this does is call's the current State's `OnStateExit(Player player)` method,  sets the new state, then calls that new State's `OnStateEnter(Player player)` method. So if, for some reason, you need to override the `SetState()` method in one of your states, you **must** call `base.SetState()`  from within it.

`IInputHandler` contains the methods that will be called when a User presses a key or button. A state can override whichever methods are needed, however `State.cs` must still implement them all. The methods currently declared in `IInputHandler` are:

```C#
    void OnMovePressed(Player player, Direction direction);
    void OnJumpPressed(Player player);

    void OnMoveReleased(Player player, Direction direction);
    void OnJumpReleased(Player player);

    void OnNothingPressed(Player player);
```
These are pretty self-explanatory. These will be called by the InputSystem when certain buttons are pressed by the User and whichever State is currently set on the character will handle them.. Again, any class that extends `State` can override these methods and do whatever they want with them. 

# How it Works

## Starting Up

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
            //We need to pass the Move onto the new state so it doesn't get skipped.
            player.State.OnMovePressed(player, direction);
        }
```

The character was in the `IdleState` when the InputSystem called its `OnMovePressed` method. We set the character's new state by getting the cached MoveState by calling `player.states[StateType.MOVE]`, then we pass the move along to the newly set `MoveState`.

## Main Loop
After the character is initialized, it moves to the `Update()` method. The only thing called here is the current state's `Tick()` method. So almost all character logic will be handled by the State. 

### Handling User Input
The `InputSystem` runs side-by-side with the character's `Update()` method. Every frame, it will check for certain key presses in its own `Update()` method and handle them accordingly:

```C#
    void Update()
    {
        
        //Nothing was pressed
        if (!Input.anyKey)
        {
            player.State.OnNothingPressed(player);
            return;
        }
        if (Input.GetAxis("Horizontal") < 0) //Input.GetKeyDown(KeyCode.A)) // left
        {
            player.State.OnMovePressed(player, Direction.LEFT);
        }
        if (Input.GetAxis("Horizontal") > 0) //Input.GetKeyDown(KeyCode.D)) // right
        {
            player.State.OnMovePressed(player, Direction.RIGHT);
        }
        if (Input.GetKeyDown(KeyCode.Space)) // jump
        {
            player.State.OnJumpPressed(player);
        }

    }
```

It simply tells the state which method to run depending on what was pressed. From here, the program flow continues into whichever State is set, and the character actions will take place there.

The basic flow looks something like this:

![Program Flow](https://i.imgur.com/Do0vn9L.png)

The `InputSystem` constantly checks for input and sends it along to the State which updates the character accordingly. The `Player` script is constantly looping as well and calling `State.Tick()`. It's essentially "pulling" updates from the state to draw to the screen.