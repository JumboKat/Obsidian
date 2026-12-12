The traditional notion of an **agent** is an entity that performs actions. A **rational agent** selects actions it expects to achieve the best outcome. It perceives information from its environment via **sensors** and interacts with it via **actuators**. 

In AI, this definition slightly differs. Instead, an agent is an autonomous entity that perceives its environment via sensors and acts upon it with actuators to achieve specific goals. 
### Environment Characteristics
When talking about [[Search||search]], we make the assumption that an environment is:
- Fully observable: the agent can detect all information required to make a decision.
- Deterministic: the agent can predict the next state based on the current state and its subsequent action.
- Static: the environment does not change during the agent's deliberation (as opposed to dynamic, where the environment can change while the agent deliberates).
- Sequential: an action can affect future decisions (in an episodic environment, actions in one episode do not affect later episodes. Ex: classifying independent images).
- Discrete: distinct states and actions that can be considered separately (e.g. chess). By contrast, an autonomous vehicle operates in a continuous-state and continuous-time environment. 
- Single agent: there is no interaction between other agents that could affect outcomes.