# Campaing Overseer

Before you start creating your own campaings, you have to understand and know how to use the most important node in this plugin, the **CampaingOverseer* which is responsible for loading, saving, and handling Campaings during the runtime of your game. This node is an "Autoload" meaning that this node functions as a Singleton where you can reference in any part of your code.

## Methods

## Signals

## Properties

### How to use

# Creating Campaings

If you are going to start the production of the Scenes of your game, you have to start with the **Campaing** node. The Campaing Node is the starting line of every game made with this plugin, and essentially dictates the main features present in the game.

The logic behind the usage of this approach is to:

- Avoid having nodes being instantiated in a time were they are unnecessary (essentially reserving the use of Singletons only when they are essential to the entire workings of the plugin).
- Allow the game developer choose which features each campaing has (you can have multiple campaings in a single game, each of them working in a separate way).
- Be able to visualize which features are present in a Campaing, by instantiating them in the Editor.

## Methods

## Signals

## Properties

### How to use
