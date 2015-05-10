# Abstract Factory

The implementation is found in:

**src/main/java/omc_design_patterns.design_patterns.creational.abstr.factory**

## What is it?
The Abstract Factory creational pattern defines an interface, X, for a family of factories. This abstraction allows a client to rely on a set of methods that are implemented by concrete factories of the type X without requiring  knowledge of the underlying concretion of the object or factory.

## NittyGritty
In this implementation, miners have a dependency on a GemCreator type which is an interface for factories that produce RedGem and BlueGem types. Two types of concrete factories exist: MinorGemCreator and MajorGemCreator. These two GemCreator subtypes have different implementations which produce gems of the types RedGem and BlueGem. In the MineRun entry-point class, various miners are configured with different implementations of the GemCreator factory and find different collections of Red or Blue gems depending on their configured GemCreator.

# Builder Pattern

The implementations is found in:
**src/main/java/omc_design_patterns.design_patterns.creational.builder**

## What is it?
The Builder creational pattern defines an interface for constructing an object incrementally. It is used to separate the details of construction from the process of construction. 

For example, say we have an Architect who wants to hire someone to build a house. The Architect is only concerned with different WAYS to build a house. That is, the Architect first and foremost wants a Builder who can: lay the foundation, create a master bedroom, create a bathroom, create another bedroom, create a kitchen, etc. The Architect does not CARE about how a particular Builder lays foundation or creates a bedroom, she just wants to know that the Builder can do this independent of previous steps and follow her instructions. 

Now say we have RedBuilder and BlueBuilder. They meet the requirements of the Architect, as they work for the same company, but they have drastically different techniques of building houses. For example, the RedBuilder produces bed rooms that are red with individual thermostats in each room while the BlueBuilder produces bed rooms that are blue with refridgerators in each room. The resulting house will be _FUNDAMENTALLY DIFFERENT_ depending on the type of Builder used by the Architect. However if the Architect tells a Builder to build a house with a master bedroom, a bathroom, and a door then both Builders will successfully provide the Architect with these things. Moreover the Architect is aware of the Builder she is using and can ask the Builder to perform specific actions for her (e.g. After the house is built by the RedBuilder, the Architect can ask him to set all of the thermostats to 65 degrees Fahrenheit.)

## Nitty Gritty