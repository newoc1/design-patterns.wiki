# Abstract Factory

The implementation is found in:

**src/main/java/omc_design_patterns.design_patterns.creational.abstr.factory**

## What is it?
The Abstract Factory creational pattern defines an interface, X, for a family of factories. This abstraction allows a client to rely on a set of methods that are implemented by concrete factories of the type X without requiring  knowledge of the underlying concretion of the object or factory.

## NittyGritty
In this implementation, miners have a dependency on a GemCreator type which is an interface for factories that produce RedGem and BlueGem types. Two types of concrete factories exist: MinorGemCreator and MajorGemCreator. These two GemCreator subtypes have different implementations which produce gems of the types RedGem and BlueGem. In the MineRun entry-point class, various miners are configured with different implementations of the GemCreator factory and find different collections of Red or Blue gems depending on their configured GemCreator.

# Builder Pattern

The implementation is found in:

**src/main/java/omc_design_patterns.design_patterns.creational.builder**

## What is it?
The Builder creational pattern defines an interface for constructing an object incrementally. It is used to separate the details of construction from the process of construction. 

For example, say we have an Architect who wants to hire someone to build a house. The Architect is only concerned with different WAYS to build a house. That is, the Architect first and foremost wants a Builder who can: lay the foundation, create a master bedroom, create a bathroom, create another bedroom, create a kitchen, etc. The Architect does not CARE about how a particular Builder lays foundation or creates a bedroom, she just wants to know that the Builder can do this independent of previous steps and follow her instructions. 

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