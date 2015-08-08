# Chain of Responsibility
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.chain_of_responsibility

## What is it?
A Chain of Responsibility pattern defines an interface T for a set of classes which implement a method that either handles the client's request directly or passes the request to another class of type T. For example, a set of objects of type T that form a directed acyclic graph (or a simple linked list) in which each object attempts to handle the request or passes the request to the next object if it is unable to handle the request.

## NG
`HeadQuarters` provides a place for `Citizen`s to request orders. It serves as the entry point for a `Citizen` as well as holds the configuration details for the `Commander`s to function correctly.

A `Citizen` who wants to get back to work must acquire an instance of `HeadQuarters` and call `requestOrder(RequestOrder requestOrder)`. This will give the `Citizen` an `Order` with which they may call `executeOrder()` upon.

The `Commander` type declares the interface for the classes that comprise the Chain of Responsibility. Here is an example implementation:
```
public class ArmyLeadEngineer implements Commander {
	private Commander commander;

	public ArmyLeadEngineer(Commander commander){
		this.commander = commander;
	}
	
	@Override
	public Order giveCommand(RequestOrder requestOrder) {
		Order order;
		if (requestOrder.getSkillset().contains(Skill.CONSTRUCTION)) {
			order = new ConstructionOrder();
		} else {
			try {
				order = commander.giveCommand(requestOrder);
			} catch (NullPointerException npe) {
				order = null;
			}
		}
		return order;
	}
}
```
The `giveCommand(RequestOrder)` method attempts to construct an order using the given `RequestOrder`. If certain conditions are not met or the `ArmyLeadEngineer` is not able to do so, he passes the requestOrder to his referenced `Commander`. The same method is called with the referenced commander.
We also decouple the exact implementation of `Commander` so that the code is more maintainable.

The main code looks like this:
```
		Citizen soldier = new CitizenImpl(Skill.SOLDIERING);
		Citizen constructionWorker = new CitizenImpl(Skill.CONSTRUCTION);
		
		HeadQuarters HQ = HeadQuartersCreator.establishHQ();
		
		soldier.requestOrderFromHQ(HQ);
		soldier.executeOrder();
		constructionWorker.requestOrderFromHQ(HQ);
		constructionWorker.executeOrder();
```

In this way neither the soldier or HQ had to directly resolve which commander to use as the responsibility of which kind of `Order` is generated falls upon the first `Commander` who can handle the `RequestOrder` given that it meets the right conditions.

# Command
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.command

## What is it?
Decouple an action from a caller and a receiver. An intermediary object holds context and the operations it performs on the receiver instead of putting it all in the caller. Typically used as an OOP version of a callback function. Useful in writing undo/redo functionality.

##NG

Various commands' `execute()` methods can be called to perform an action on their configured receiver. 
```
public class ExerciseCommand implements PetCommand {
	private Dog dog;

	public ExerciseCommand(Dog dog) {
		this.dog = dog;
	}

	@Override
	public void execute() {
		DogToy dogToy = new DogToy();
		dogToy.setName("Squeaky toy");
		dog.play(dogToy);
		dog.walk();
	}
}
```

The invoker (i.e. the Pet Owner) does not need to know the details of all of these methods, but wants a convenient interface for performing actions on the receiver (i.e. the Dog).
```
public class PetOwner {
	
	public void callCommand(PetCommand command){
		command.execute();
	}
}
```

At a high level we see that the command pattern can be used like this:
```
		Dog dog = new Dog();
		PetOwner owner = new PetOwner();
		PetCommand feedCommand = new FeedDogCommand(dog);
		PetCommand exerciseCommand = new ExerciseCommand(dog);
		owner.callCommand(feedCommand);
		owner.callCommand(exerciseCommand);
```
In the future, if we so wish, we may write new `PetCommand` sub-classes that perform new actions, but the `PetOwner` does need working knowledge of the innards of the command. For example, we could write a `GroomCommand` that phones a `DogGroomer` who performs a variety of cleaning procedures on the `Dog` and also call a subsystem that fines the invoker (i.e. `PetOwner`) for services rendered.