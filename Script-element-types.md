## Script element types

There are 4 general types of elements: Events, Conditions, Actions and Expressions.

## Events

Event is the main building block for State type scripts. Events must be attached to the root control to work correctly. Most common event parameters (though not universal) are:

**Conditions:** A set of conditions which must be met for event to trigger

**Actions:** A set of actions to execute when conditions are met (that is, all evaluate to True)

**UpdateInterval:** How often the game checks if the conditions are met; it is measured in game steps, 1 second = 10 steps

## Conditions

Condition is a logic block which returns True or False, depending on condition type. These must be placed in Condition block(s) of an event.

## Actions

Action is an execution block. Actions are executed when an event is triggered. These must be placed in Action block(s) of an event.

## Expression

Every other block element is an expression. Expression consists of name and value.