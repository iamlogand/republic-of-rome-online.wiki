This page is a work in progress

Republic of Rome Online is a React web application with a Django-based backend server. The server is does most of the heavy lifting - it's responsible for storing, updating and propagating game state, where game state refers to things like the current phase, the senators in each faction, and the location of Rome's active forces. The web application's job is to facilitate user interaction, and is generally not trusted by the server or given any real responsibility.

The main gameplay loop is centred around players taking actions, such as transferring money to another faction, attempting to attract a knight, or voting "yea" for the current proposal. These actions modify game state.

Game state can also be modified by non-player-driven procedures, such as wars increasing unrest, senators earning revenue, and combat resolving. In this system, these known as "effects".

To keep things organized and consistent, all actions and effects are structured as command objects, see the [command pattern](https://en.wikipedia.org/wiki/Command_pattern). Each command object is centrally referenced in the action registry or the effect registry.

### The action lifecycle

Before a player can perform an action, they need to know what types of actions they can perform, and how they can configure each available action. As an example, let's take the action where a player attempts to attracts a knight. This action can only be performed during the forum phase, and by the player who has the current initiative. It involves selecting a senator and deciding how much money to invest.

After any previous action or effects have finished executing, the server takes a snapshot of the current game state. It uses this snapshot to check whether each action in the action registry is available to each player right now. Every available action is sent to the relevant player's client (via a WebSocket connection) with game-state specific information relating to that action, which is known as the action's schema. Not only does the schema describe how the action should be represented in the UI, it describes what data the client's request must include when submitting that action. This information is described using a JSON-based domain-specific language (DSL) that I'm naming "action schema language".

When the client web application receives some available actions, for each one it uses the schema to build a button, or for more complex actions, to build a form. For the "Attract knight" action, the web application will build a form that lets the player select a hopeful senator, and choose how much money to invest in the attempt. In this case, the schema will also include instructions that the web application can use to calculate the probability of success based on real time user input without having to talk to the server.

Available actions and action schemas are only calculated once each time game state changes, then cached to the database. If a player closes their browser then comes back, the server doesn't have to analyze the game state to determine their available actions again, it just retrieves them from the database and sends them.

When the player submits an action, their client sends a request to the server's API. This request should contain information about the type of action, and any schema-specific data. The server maps the request to the appropriate action command object in the action registry, and executes it, which involves input data validation and modifications to game state. Continuing with the attract knight example, suppose Cornelius successfully attracted a knight, the relevant senator object's knights value their is changed by +1, his talents value is changed by -2 and a log object is created that describes the event (e.g. "Cornelius successfully attracted a knight, spending 2T.").