# Adapter
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.structural.adapter

## What is it?
The adapter structural pattern provides a way for a target interface to provide support for external interfaces that do not match the domain interface.

## Nitty Gritty
This implementation has a man going to the store to eat all the pastries they have. The store `BigMart` provides a method for obtaining a `Pastry` in the `LinkedList`. One `Pastry` implementation is `Croissant` which has an `eatPastry` method which returns the health that is restored. One may treat `Cake` and `Chocolate Cake` as some external interface.

The `CakeAdapter` implements the `Pastry` interface and has a reference to an instance of `Cake` via its constructor. The `CakeAdapter` overrides the `eatPastry` method and has a small amount of logic that allows the cake to be eaten and return the hp that is restored.

```
public class CakeAdapter implements Pastry{
	private Cake cake;
	public CakeAdapter(Cake cake){
		this.cake = cake;
	}
	@Override
	public int eatPastry() {
		int healthRestored = 0;
		if(cake.eatCake()){
			healthRestored = cake.getHealthRestore();
		}
		return healthRestored;
	}
}
```
In this way, the client can still use the same interface for eating pastries.


# Bridge
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.structural.bridge

## What is it?
The bridge pattern separates an interface hierarchy from the implementation hierarchy, but gives the client a way to access a variety of interdependent implementations with common abstraction. The common abstraction acts like a _bridge_ to unique implementation hierarchies. A common example is the link between a `TV` supertype and a `Remote` supertype via an abstraction that describes the relationship between a `TV` and a `Remote` (e.g. `pressPower(Remote remote)` located in `AbstractTV`). There can be many types of `TVs` and `Remotes`, but they will always provide the functionality specified in the bridge abstraction.

## NG
In this implementation there are travelers who wish to go to some destination but require a navigator to do so, as only navigators know how to get to the specific `Location`s that the `Traveler` wishes to go to.

The `AbstractNavigator` class stores a `Vehicle` reference, an abstract `guideTraveler(Traveler traveler)` method, and a variety of other methods that should be common to any navigator. Subclasses of `AbstractNavigator` implement `guideTraveler(Traveler traveler)` and other functionality like `checkDilithiumCrystals()`. Thus we provide the client with common functionality while allowing future `AbstractNavigators` and `Vehicles` to be implemented in a decoupled way.

For example, lets say that our travelers are unhappy with the `Galley` conditions and instead invest in our company given we provide `ShipNavigators` a new ship type.
So we implement `Steamship` which implements the interface, `Vehicle`, and has unique characteristics that allow the ship to travel faster and more reliably in all weather. However, we must train new `ShipNavigators` by also implementing an interface called `SteamshipOperator`. The changes do not propagate very far as the client only uses the relationship as defined in the abstraction `AbstractNavigator`. The subclasses are free to implement whatever functionality they need to accomplish the main task of moving a `Traveler` from point A to point B.

