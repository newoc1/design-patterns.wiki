# Abstract Factory

The implementation is found in:

**src/main/java/omc_design_patterns.design_patterns.creational.abstr.factory**

## What is it?
The Abstract Factory creational pattern defines an interface, X, for a family of factories. This abstraction allows a client to rely on a set of methods that are implemented by concrete factories of the type X without requiring  knowledge of the underlying concretion of the object or factory.

## NittyGritty
In this implementation, miners have a dependency on a GemCreator type which is an interface for factories that produce RedGem and BlueGem types. Two types of concrete factories exist: MinorGemCreator and MajorGemCreator. These two GemCreator subtypes have different implementations which produce gems of the types RedGem and BlueGem. In the MineRun entry-point class, various miners are configured with different implementations of the GemCreator factory and find different collections of Red or Blue gems depending on their configured GemCreator.