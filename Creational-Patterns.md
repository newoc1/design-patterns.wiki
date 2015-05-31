# Abstract Factory

The implementation is found in:

**src/main/java/omc_design_patterns.design_patterns.creational.abstr.factory**

## What is it?
The Abstract Factory creational pattern defines an interface, X, for a family of factories. This abstraction allows a client to rely on a set of methods that are implemented by concrete factories of the type X without requiring  knowledge of the underlying concretion of the object or factory.

## Nitty Gritty
In this implementation, miners have a dependency on a GemCreator type which is an interface for factories that produce RedGem and BlueGem types. Two types of concrete factories exist: MinorGemCreator and MajorGemCreator. These two GemCreator subtypes have different implementations which produce gems of the types RedGem and BlueGem. In the MineRun entry-point class, various miners are configured with different implementations of the GemCreator factory and find different collections of Red or Blue gems depending on their configured GemCreator.






# Builder Pattern

The implementation is found in:

**src/main/java/omc_design_patterns.design_patterns.creational.builder**

## What is it?
The Builder creational pattern defines an interface for constructing an object incrementally. It is used to separate the details of construction from the process of construction. 

For example, say we have an Architect who wants to hire someone to build a house. The Architect is only concerned with different WAYS to build a house. That is, the Architect first and foremost wants a Builder who can: lay the foundation, create a master bedroom, create a bathroom, create another bedroom, create a kitchen, etc. The Architect does not CARE about how a particular Builder lays foundation or creates a bedroom, she just wants to know that the Builder can do this and follow her instructions. 

Now say we have RedBuilder and BlueBuilder. They meet the requirements of the Architect, as they work for the same company, but they have drastically different techniques of building houses. For example, the RedBuilder produces bed rooms that are red with space heaters in each room while the BlueBuilder produces bed rooms that are blue with refridgerators in each room. The resulting house will be _FUNDAMENTALLY DIFFERENT_ depending on the type of Builder used by the Architect. However if the Architect tells a Builder to build a house with a master bedroom, a bathroom, and a door then both Builders will successfully provide the Architect with these things. Moreover the Architect is aware of the Builder she is using and can ask the Builder to perform specific actions for her (e.g. After the house is built by the RedBuilder, the Architect can ask him to turn on all of the space heaters)

## Nitty Gritty
The implementation found in my code involves a battle between a wizard and two goblins. The wizard and goblins have a variety of attributes and methods that allows them to exchange blows/spells. There is a lot of "spice" in this implementation as I wanted the end result to be more engaging than just simply printing out some spells. The heart of the Builder pattern lies within the arcane_arts package where there are two main sub-packages: spells and spell builders. 

The `SpellBuilder` interface defines a beginning of the incantation (i.e. usually where you would create the end object you are adding on to), a variety of spell casts, and an end incantation method (i.e. where the desired object is returned.) The two types of `SpellBuilder`s produce different spells depending on the spell cast chain. The `MinorSpellBuilder` may produce `MinorSpell`s (e.g. `Meteor`, `ArcaneMissile`, `SteamBlast`, etc.) which have the unique property of life leech (i.e. wizard regains health) when damaging an opponent. The `MajorSpellBuilder` may produce `MajorSpell`s (e.g. `AncientVolcano`, `TidalWave`, `ArcaneBarrage`, etc.) which may have the unique property of a power level and damage over time. At run-time, when the wizard is fighting the goblins in a faux-gameloop, a random `SpellBuilder` is picked and the wizard casts a random chain of elements for the spell. If the wizard has a `MinorSpellBuilder`, then `MinorSpell`s are chosen based off of boolean flags for the elements (e.g. fire == true && air == true, with others false, results in an `ArcaneMissile`). With a `MajorSpellBuilder`, the `MajorSpell`s are chosen based off of the integer count of the casts for a particular element (e.g. casting water three times or more, with no other element casts, will result in a `TidalWave` spell.) Thus using the same interface, both builders produce spells with wildly different properties. Example code from `WizardApprentice` class:
```
	@Override
	public <T extends SpellBuilder> T buildSpell(T spellBuilder) {
		if (spellBuilder.getSpellLevel() > 2) {
			System.out
					.println("Wizard is not high enough level to use these spells.");
		}
		Integer spellChain = rand.nextInt(8);
		spellBuilder.beginIncantation();
		for (int i = spellChain; i > 0; i--) {
			chooseRandomElement(spellBuilder);
		}
		return spellBuilder;
	}

	@Override
	public void castSpells(Enemy enemy) {
		Integer randInt = rand.nextInt(2);
		if(randInt == 0){

			MinorSpellBuilder spellBuilder = buildSpell(new MinorSpellBuilder());
			spellBuilder.castMinorSpell(this).hit(enemy);
		}
		else{
			MajorSpellBuilder spellBuilder = buildSpell(new MajorSpellBuilder());
			spellBuilder.castMajorSpell().hit(enemy);
		}
		
	}
```
We see that buildSpell() may be called with both the `MajorSpellBuilder` and the `MinorSpellBuilder`. Regardless of the type of `SpellBuilder` we return a hydrated subtype of `SpellBuilder`. The method does not _care_ how the `SpellBuilder` operates, it just wants it to perform the operations we specify in `buildSpell()`. After calling `buildSpell()`, we can call methods specific to that `SpellBuilder` as seen with `castMinorSpell(this)` and `castMajorSpell(this)` where `this` is the calling Wizard. Finally, we do have a common super type of `Spell` that declares a method called `hit(Enemy enemy)` which we see is called in both cases. However the implementations of the hit methods are very different and it is certainly okay to define different methods for different types of spells. Perhaps there may be a `HealingSpellBuilder` where we replace
`spellBuilder.castMinorSpell(this).hit(enemy);`
with
`spellBuilder.castHealingSpell(this).heal();`.

Regardless, one can see how the builder pattern is used to create a common process for constructing `Spells` while delegating the details of construction to Builder classes.






# Factory

The implementation is found in:

**src/main/java/omc_design_patterns.design_patterns.creational.factory**

## What is it?
The Factory creational pattern localizes complex configuration of subtypes of a common type. A Factory's subclasses or the factory itself return various subclasses of a common class/interface. 

## Nitty Gritty
In the "ships" package a `Ship` interface is defined as well as an `AbstractShip` class and a few concrete subclasses (e.g. `CapitalShip`). Each ship has a hull rating, shield rating, an arsenal of weapons, and sometimes unique traits. 

In the "ship_weapons" package a `ShipWeapon` abstract class is defined as well as subclass weapons: Laser, Minigun, MissileLauncher, and Railgun. Each weapon has a damage rating, name, and an energy cost.

The "ship_factories" package contains the implementation of the Factory pattern. Most java Factory patterns you see on the web tend to be _parameterized_ factory implementations. My version of the factory pattern is the _subclass_ factory. This means all of the subclasses have a common `createShip()` method which will create an object of the type `Ship`. I used generics to specify the sub-types in each sub-factory so that a client does not need to cast as long as they expect the right type from the factory. Regardless, if the client expects a `Ship` object from a factory then every single factory will fulfill that contract.

Let's take `CorvetteFactory` as an example.
```
public class CorvetteFactory implements ShipCreator<Corvette>{

	@Override
	public Corvette createShip() {
		Corvette corvette = new Corvette();
		corvette.setHull(250);
		corvette.setShields(1000);
		corvette.setEnergyReservoir(750);
		//outfit with weapons
		List<ShipWeapon> corvetteWeapons = new LinkedList<>();
		corvetteWeapons.add(new Laser("Vaporizer XII", 60, 50));
		corvette.setShipWeapons(corvetteWeapons);
		return corvette;
	}
}
```
`CorvetteFactory` implements the `ShipCreator` interface with the upper bounded type parameter `<T extends Ship>` set to `Corvette`. We see that a `Corvette` is instantiated and configured with relevant parameters, some of which need to be configured themselves (e.g. `Laser` is instantiated in a specific way for `Corvette`s.) This allows for a more flexible design as we can create subclasses or siblings of `CorvetteFactory` such as `MalcolmSoloCorvetteFactory` which could give the `Corvette`s returned from the `createShip()` method new properties. For example:
```
public class MalcolmSoloCorvetteFactory implements ShipCreator<Corvette>{

	@Override
	public Corvette createShip() {
		Corvette corvette = new FireflyFalcon();
		corvette.setHull(500);
		corvette.setShields(1500);
		corvette.setEnergyReservoir(1750);
		//outfit with weapons
		List<ShipWeapon> corvetteWeapons = new LinkedList<>();
		corvetteWeapons.add(new Laser("Vaporizer XII", 60, 50));
		corvetteWeapons.add(new Minigun("ShredStalker", 80, 60));
		corvette.setShipWeapons(corvetteWeapons);
                //outfit with plasma boosters
                corvette.setPlasmaBoosters(new PlasmaBoosters());
		return corvette;
	}
}
```

Let's look at the main method (i.e. client) that uses these factories.
```
		//Team 1
		List<Ship> team1 = new ArrayList<>();
		//Team2
		List<Ship> team2 = new ArrayList<>();
		List<List<Ship>> teams = new ArrayList<>();
		teams.add(team1);
		teams.add(team2);
		for(List<Ship> team:teams){
			team.add(Shipyard.capitalShipFactory.createShip());
			for(int i = 0; i <10; i ++){
				team.add(Shipyard.frigateFactory.createShip());
				team.add(Shipyard.corvetteFactory.createShip());
				if( i % 2 == 0){
					team.add(Shipyard.cruiserFactory.createShip());
					team.add(Shipyard.destroyerFactory.createShip());
				}
			}
		}
```
The teams are comprised of `Ship`s. The client doesn't _need_ to maintain a list of `Ship` sub-types and their configurations. Instead the client is left with a convenient api for constructing these objects and using them at will. The factories hide the configuration of the objects they're creating and allow the client to use them based on the interface. 

# Prototype

The implementation is found in:

**src/main/java/omc_design_patterns.design_patterns.creational.prototype**

## What is it?
The prototype pattern declares an interface for products with a clone method which clones all of the properties of the product at runtime and produces a copy of the product. The cloned product can then be modified with new data or functions.

##Nitty Gritty
This implementation involves a substance called Eteri. The Eteri abstract class defines a few common fields and declares an `abstract clone(EteriAttribute eteriAttribute)` method. A concrete subtype called `SourceEteri` is used as the template for new Eteria.

This implementation persists data that is input at runtime by the client and takes advantage of a command line interface. The program attempts to read from a json file at startup. If no valid data is found then it loads in a default `SourceEteri` with base properties. The user is then allowed to print out all of the Eteria using the `EteriaRegistry` class, search for Eteria by name, or terminate the program. If the user searches for an Eteri by name and finds one, then they are presented with the option to begin the forging process. This will take the user through the process of cloning the Eteri they have found and creating a new Eteri from it with an EteriAttribute of their choosing.

Overall this implementation was fairly simple outside of the command line interface. I know this implementation could be cleaned up quite a bit in terms of exception handling and modularization. However it does demonstrate the basic idea of the prototype pattern which is to write classes that vary by functions and properties without the need for a set of hardcoded types and corresponding factories for those types (as seen in the Factory implementation with the `Ship` types and corresponding factories.) In effect it is runtime inheritance. A class is extended with extra functionality.

In my example we have an Eteri type with a list of EteriAttributes. These attributes declare a name, power level, and a list of Eteri that the EteriAttribute makes the current Eteri compatible with. The forging process requires the creation of a new EteriAttribute and the cloning of an Eteri. When the Eteri is cloned, all of its properties are cloned as well. The new EteriAttribute is then added on to the new Eteri and it is given a new name. In this way each Eteri and its children can branch off into an infinite number of new Eteri with brand new attributes without ever touching the source code. It would be interesting to find a way to create new Eteri "methods" based off of some aggregate of the input data (i.e. user inputs "hit", "enemy", "fire" for an EteriAttribute creates a fire damage attack. User inputs "imbue", "weapon", "fire" allows the Eteri to imbue a character's weapon with fire.

# Singleton

The implementation is found in:

**src/main/java/omc_design_patterns.design_patterns.creational.singleton**

## What is it?
A class that defines a static way to get a single globally shared instance of the class. 

## NittyGritty
### Foreword
**Not a big fan of Singletons and this implementation shows why. If a system starts to get remotely complex, you should consider using different patterns.**

This example involves a rambunctious group of gremlins and a solemn gatekeeper of the legendary Pizza Heaven. The `Gatekeeper` is an enumerated type (with only INSTANCE as a type) with a few methods defined. The Gatekeeper acts as the Singleton, but note that the "extendability" proviso in the GOF book is not possible with enums. The Gatekeeper has a reference to a `Gate` object which is opened and closed depending on whether a gremlin is currently eating pizza. The `Gatekeeper` also keeps reference to a a `Stack` of gremlins so he may keep track of which gremlins have already gone through to Pizza Heaven.

In general, the main thread here involves Gremlins trying to get into Pizza Heaven, but finding that Pizza Heaven is already occupied and so they must wait. The `Gatekeeper` controls the `Gate` and thus defines the single entry point into Pizza Heaven. 

## On a more serious note.
So is the Singleton pattern useful here? Couldn't we just have multiple `Gatekeeper`s? 

Honestly, we don't need the Singleton pattern here and in general Singletons are a code smell. It is hard to tell when to use a Singleton pattern as they are most often useful when you see something in an existing system that is used ubiquitously but is instantiated often and operates on top of your system rather as part of it. The most common example being a Logging function since they don't affect logic at all. Often times people will get carried away with the idea that something must be unique and global (like in this example) and thus immediately turn to the Singleton pattern because it is simple to implement.


