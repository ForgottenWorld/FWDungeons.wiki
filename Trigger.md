## What is a Trigger?

Triggers are the main entry point for interaction within a dungeon. They do things when players walk into them.

## Best practices

There are few things you have to keep in mind when adding triggers. The amount you add doesn't really impact performance, but the engine prefers when the triggers are well distributed. In practice, you should avoid placing many triggers very close to each other. Try not to make them too tiny as well, as players could bypass them.

## Activation rationale

A trigger can be configured to activate when either a single player or all players have entered it. Triggers only activate once for the duration of run.

## Effect of the trigger

The effect of triggers is defined through a bespoke DSL, documentation will be added once the API becomes more stable.