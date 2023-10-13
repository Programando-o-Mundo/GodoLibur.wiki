# Campaing Overseer

Probably the most important node in this library is the **CampaingOverseer**, which is responsible for loading, saving and creating new Campaings during the runtime of your game. It is also the node were the developer get's access to the currently ongoing campaing.

You don't need to instantiate this node, because this node works as a Singleton (AutoLoad) in the project, meaning you can actually get this node from everywhere in the code.
