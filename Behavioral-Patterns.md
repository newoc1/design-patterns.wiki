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

# Interpreter
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.interpreter

## What is it?
The interpreter behavioral pattern creates a unified method for representing and executing the various permutations of method calls. It coerces the set of methods/tools used (i.e. the language) into an abstract syntax tree (i.e a grammar) so that the client may call a single recursive interpret() method on the AST root. This avoids the need to write more methods for specific permutations of the methods used to perform the business logic.

##NG
A `Robot` has a `RobotMovementActuator` that controls the `Robot`'s movement facilities. The `Robot` class has two methods that do "actual work" called `moveLeft()` and `moveRight()`. The `RobotMovementActuator` looks like this:
```
public class RobotMovementActuator {
	private Robot robot;

	public Robot getRobot() {
		return robot;
	}

	public void setRobot(Robot robot) {
		this.robot = robot;
	}
	
	public void interpretCommand(RobotCommand robotCommand){
		robotCommand.interpret(robot);
	}
	
}
```
This decouples the interpretation of a `RobotCommand` from the `Robot` itself. `RobotCommand` is also simple:
```
public abstract class RobotCommand {
	public abstract void interpret(Robot robot);
}
```
and has nonterminal and terminal variants. The implemented nonterminal variant is the repetition node:
```
public class MoveRepeatCommand extends NonterminalRobotCommand {
	private int timesToRepeatCommand;
	public MoveRepeatCommand(RobotCommand robotCommand) {
		super(robotCommand);
	}
	public MoveRepeatCommand(RobotCommand robotCommand, int timesToRepeatCommand) {
		super(robotCommand);
		this.timesToRepeatCommand = timesToRepeatCommand;
	}

	@Override
	public void interpret(Robot robot) {
		for(int i = 0; i < timesToRepeatCommand; i++){
			this.getRobotCommand().interpret(robot);
		}
		
	}
}
```
The nonterminal subtypes hold reference to another nonterminal or terminal `RobotCommand` which is used in their respective `interpret(Robot)` method as seen above. An example of the terminal variant is:
```
public class MoveRightCommand extends TerminalRobotCommand{

	@Override
	public void interpret(Robot robot) {
		robot.moveRight();
	}

}
```
Where the `interpret(Robot)` method calls a method on the passed receiver. This shows the power of the interpreter command in that complexity can arise from simplicity. We could create one "sentence" and give it to multiple robots' actuators so that they would all perform the same operations. For example:
```
for(Robot robot: robots){
    robot.getRobotActuator().interpretCommand(robotRepeatMove);
}
```

# Iterator
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.iterator

## What is it?
The iterator pattern provides specific methods of accessing objects within an aggregate (i.e. lists, sets, stacks, etc.).

## NG
I implemented a LRU replacement algorithm on top of a List implementation. The aggregate in this scenario would be `LRUImpl` which looks like this:
```
public class LRUImpl implements LRU {
	private List<LRUItem> items;
	private LRUIterator iterator;
		
	public LRUImpl(List<LRUItem> items){
		this.items = items;
		iterator = new LRUIteratorImpl(items);
	}
	@Override
	public LRUIterator getIterator() {
		return iterator;
	}
}
```
The implementation of the aggregate (i.e. LRU) holds a reference to its iterator and a `List`. The iterator `LRUIteratorImpl` looks like this:
```
public class LRUIteratorImpl implements LRUIterator {
	private Deque<LRUItem> items;
	private int highestLevel;
	private LRUItem candidateNextItem;
	
	public LRUIteratorImpl(List<LRUItem> items){
		this.items = new ArrayDeque<>(items);
		highestLevel = 0;
	}
	
	@Override
	public LRUIterator next() {
		highestLevel = 0;
		candidateNextItem = null;
		for(int i = 0; i < items.size();i++){
			LRUItem itemInStack = items.pop();
			itemInStack.incrementLevel();
			if(itemInStack.getLevel() >= highestLevel){
				if(candidateNextItem != null){
					items.addLast(candidateNextItem);
				}
				candidateNextItem = itemInStack;
			}
			else{
				items.addLast(itemInStack);
			}
		}
		items.addLast(candidateNextItem);
		return this;
	}

	@Override
	public LRUItem getItem() {
		LRUItem item = candidateNextItem;
		candidateNextItem.decrementLevel();
		return item;
	}
}
```
The iterator is responsible for storing state and providing the algorithm that clients use to retrieve the "next" item of the aggregate. In particular, it stores the reference to `LRUItem` list on which it operates as well as some variables it needs to realize the algorithm. The `next()` algorithm iterates over the entire list and compares the item's level to the highest value (i.e. least recently used) seen so far. It also integrates a sort of round robin mechanic where every call to `next()` will offset one of the item's levels so that we ensure fairness.

At a high level we can simply use the iterator like so:
```
Random random = new Random();
for(int i = 0; i < 100000; i++){
        LRUItem nextItem = lru.getIterator().next().getItem();
        nextItem.use();
	if(random.nextBoolean()){
		nextItem.use();
	}
}
```

# Mediator
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.mediator

## What is it?
The mediator behavioral pattern reduces the complexity of an object ecosystem by providing an object that manages object interaction. The tradeoff is complexity in the "mediator" or "director" versus complexity in the "colleague" or "subject" objects. The "colleague" objects are simpler because they don't need to maintain direct references to the objects they interact with.

## NG
Warning: This implementation looks a lot like a facade since the mediator has unidirectional relationships with its associated colleague objects. However, the mediator does provide some additional functionality that none of the colleague objects provide. Note that the physics and math may be incorrect and incomplete.

An `Archer` uses his trusty `Bow` and `Arrow` to shoot an `Enemy` off in the distance. The `Archer` knows his position (aka `Vector`) and has a method that calculates the `Vector` difference between the `Enemy` and the `Archer`. It maintains a reference to the mediator. An excerpt from the `Archer` class:
```
public class Archer {
	private Mediator mediator;
	private Vector position;
	public Archer(Vector position){
		this.position = position;
	}

	public Vector aim(Enemy enemy){
		int x = enemy.getPosition().getX() - position.getX();
		int y = enemy.getPosition().getY() - position.getY();
		int z = enemy.getPosition().getZ() - position.getZ();
		return new Vector(x, y, z);
	}
...
```
The `Bow` has a number of variables that ultimately describe its physical effect on the item that is shot. It has a reference to the `Mediator` too.
```
public class Bow {
	private Mediator mediator;
	private boolean drawn;
	private int drawWeight;
	private int drawLength;
	private int snappiness;

	public Bow(int drawWeight, int drawLength, int snappiness){
		this.drawn = false;
		this.drawWeight = drawWeight;
		this.drawLength = drawLength;
		this.setSnappiness(snappiness);
	}
	
	public int loose(){
		int drawWeight = 0;
		if(!drawn){
			System.out.println("Not drawn.");
		}
		else{
			drawWeight = this.drawWeight;
		}
		return drawWeight;
	}
	
	public void nockAndDraw(Arrow arrow){
		drawn = true;
		arrow.setNocked(true);
	}
...
```
The `Arrow` is what ultimately receives results from actions upon `Enemy`, `Archer`, and `Bow` which conceptually drive the arrow towards the target. 
```
public class Arrow {
	private Mediator mediator;
	private int mass;
	private int initialVelocity;
	private boolean loosed;
	private boolean nocked;
	private double distance;
	
	public Arrow(){
		this.loosed = false;
		this.mass = 10;
		this.nocked = false;
	}

	public void loose(int force, int changeInTime, Vector normalizedPositionOfTarget){
		loosed = true;
		initialVelocity = (force * changeInTime)/mass;
		this.distance =  Math.sqrt(Math.pow(normalizedPositionOfTarget.getX(),2)+Math.pow(normalizedPositionOfTarget.getY(),2)+Math.pow(normalizedPositionOfTarget.getZ(),2));
	}
...
```
The `Mediator` acts upon these objects (and `Enemy`) with its `shootArrow(Enemy)` method.
```
public class Mediator {
	private Archer archer;
	private Bow bow;
	private Arrow arrow;
	
	public Mediator(Archer archer, Bow bow, Arrow arrow){
		this.archer = archer;
		this.bow = bow;
		this.arrow = arrow;
		archer.setMediator(this);
		bow.setMediator(this);
		arrow.setMediator(this);
	}
	
	public void shootArrow(Enemy enemy){
		Vector aimVector = archer.aim(enemy);
		bow.nockAndDraw(arrow);
		arrow.loose(bow.loose(), bow.getDrawLength()/bow.getSnappiness() , aimVector);
		double timeToHitEnemy = arrow.getDistance()/(double)arrow.getInitialVelocity();
		System.out.println("Archer shot an arrow from a bow which took: "+timeToHitEnemy+" seconds.");
	}
}
```

There are better examples of a Mediator pattern that involve the `Colleague` communicating with a `Mediator` via an Observer pattern.

# Memento
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.memento

## What is it?
The memento behavioral pattern is a way of storing state while not breaking encapsulation. State is stored in a Memento object and then that reference is held by another object call the Caretaker. The Memento object implements two interfaces: one that closes off state access to the Caretaker and a second that provides open access to the Originator object (i.e. the one that uses the private state).

## NG
Here we have a `TimeTraveler` that must search for 12 ancient relics in order to prevent the world from getting hit by an astronomical object. Luckily, even if the `TimeTraveler`'s time runs out, he can go back in time a few years with the relics he managed to find. However, the `TimeTraveler` grows fatigued and old if the cycle continues too long and will die.

As for the Memento pattern, we save state using a `SpacetimeItemManager` which has a reference to a previous `SpacetimeItemManager` and an `InventoryMemento` which stores an `Inventory` inaccessible by any objects except the `TimeTraveler`.
```
public class SpacetimeItemManager {
	private SpacetimeItemManager prevSpacetimeItemManager;
	private InventoryMemento inventoryMemento;
...
```
The `InventoryMemento` only exposes the `Inventory` of the `TimeTraveler` to the `TimeTraveler` instance:
```
public class InventoryMemento {
	private Inventory inventory;

	public InventoryMemento(Inventory inventory){
		this.inventory = inventory;
	}
	public void setInventory(Inventory inventory) {
		this.inventory = inventory;
	}
	
	public void provideInventory(TimeTraveler timeTraveler){
		timeTraveler.setInventory(inventory);
	}
...
```
The `TimeTraveler` gives the `SpacetimeItemManager` new `InventoryMemento`s via `TimeTraveler.saveInventory()`:
```
public class TimeTraveler {
	private SpacetimeItemManager spacetimeItemManager;
	private Inventory inventory;
	private Random random;
...
	public void saveInventory(){
		SpacetimeItemManager nextSpacetimeItemManager = new SpacetimeItemManager();
		nextSpacetimeItemManager.setInventoryMemento(new InventoryMemento(inventory));
		nextSpacetimeItemManager.setPrevSpacetimeItemManager(spacetimeItemManager);
		setSpacetimeItemManager(nextSpacetimeItemManager);
	}
...
```
If you look at the code, notice that `TimeTraveler` does not expose a public accessor method for its `Inventory` variable. This way we don't break encapsulation by exposing`Inventory` references to other storage objects that could be misused.

# Observer
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.observer

## What is it?
The observer behavioral pattern creates a one-to-many relationship between two objects. The "one" side is called the Subject. The Subject has a reference to many Observers and is the side that stores state that the Observers are interested in. Often the Subject will have methods for managing its Observers and notifying them of state changes. The "many" side is called the Observer. It may have a reference to the Subject it is observing and may also be responsible for initiating state changes in the Subject.

## NG

Two brains observe a TouchSense object that is traveling along an organic map with designated danger zones. The `TouchSense` object is the Subject while the `Brain` objects are Observers. If the `TouchSense` encounters a `DangerZone` then it will notify the `Brain` objects of this. 
```
public class TouchSense implements Subject{
	private List<Observer> observers;
	private int dangerLevel;
	private int x, y;
	private Random random;
...
	@Override
	public void notifyObservers() {
		for(Observer observer: observers){
			System.out.println("updating observer.");
			observer.update();
		}
	}
	
	public void explore(OrganicMap organicMap){
		move(random.nextInt(10), random.nextInt(10));
		int key = organicMap.getKey(x, y);
		DangerZone dangerZone = organicMap.getDangerZones().get(key);
		if(dangerZone != null){
			System.out.println("Hit dangerzone.");
			dangerLevel = dangerZone.getDangerLevel();
			notifyObservers();
		}
	}
```
Each Observer responds in turn by testing if the dangerLevel on the `TouchSense` object exceeds the maximum danger level needed to produce a response. The response for the `Brain` objects is, for now, always to move the subject in a negative x and y direction. It is conceivable that different types of Observers would product different responses.
```
public class Brain implements Observer
{
	private int dangerLevel;
	private int maxDangerLevelBeforeMoving;
	private Subject subject;
	
	public Brain(int maxDangerLevelBeforeMoving){
		this.maxDangerLevelBeforeMoving = maxDangerLevelBeforeMoving;
	}
	
	@Override
	public void update() {
		this.dangerLevel = subject.getDangerLevel();
		if(dangerLevel >= maxDangerLevelBeforeMoving){
			System.out.println("Danger danger! Moving subject away.");
			subject.move(-10, -10);
		}
	}
```
Of course, the two brains don't know about each other so the subject is moved away 2 times since the Subject is iterating over its Observers when it notifies them.
```
	public void notifyObservers() {
		for(Observer observer: observers){
			System.out.println("updating observer.");
			observer.update();
		}
	}
```

# State
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.state

## What is it?
The state behavioral pattern is an alternative to monolithic conditional logic as a solution to having different actions execute while the object is in a certain state. The object that maintains state replaces some set of variables with one object that stores whatever data and methods/functions it needs. When a client calls methods on the object, then the object redirects the call of that method to a method defined in its state variable's interface. The object also provides a means to change the state of the object, but state changes may be controlled in whatever way deemed necessary.

## NG
Pretty dumb implementation.

```
public class ColorfulBlobImpl implements ColorfulBlob {
	private ColorfulBlobState colorfulBlobState;

	public ColorfulBlobImpl(ColorfulBlobState colorfulBlobState){
		this.colorfulBlobState = colorfulBlobState;
	}
	public ColorfulBlobState getColorfulBlobState() {
		return colorfulBlobState;
	}
	
	public void poke(){
		colorfulBlobState.poke(this);
	}
	
	@Override
	public void changeState(ColorfulBlobState colorfulBlobState) {
		this.colorfulBlobState = colorfulBlobState;
	}
}
```
The `ColorfulBlob` object has a `poke()` method it exposes that simply calls a similar method of its current colorfulBlobState.

`ColorfulBlobState` is an interface which defines one method `poke(ColorfulBlob)` which defines what happens when a client pokes the `ColorfulBlob`. An example is of `Green` which does:
```
public class Green implements ColorfulBlobState {

	@Override
	public void poke(ColorfulBlob colorfulBlob) {
		System.out.println("The blob vomits slime everywhere.");
		colorfulBlob.changeState(new Yellow());
	}

}
```
In this scenario the state objects themselves control the state change as a result of an action on the blob. The State pattern does not mandate state changes in this way. Sorry future self, this is a pretty bland implementation but should get the point across.

# Strategy
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.strategy

## What is it?
The strategy behavioral pattern takes a family of algorithms/processes and places each algorithm in its own object. Other objects can then reference one of these objects and use it to perform some action without explicit awareness of the implementation. The strategy pattern eliminates the need for subtype polymorphism by allowing one type to behave differently depending on the Strategy object it is configured with.

## NG
A `SuperSoldier` must be deployed with a `WeaponStrategy`. Two classes `MachineGun` and `LaserGun` implement `WeaponStrategy`. This `WeaponStrategy` is then given to the `SuperSoldier` as part of its configuration.
Here is `MachineGun`:
```
public class MachineGun implements WeaponStrategy {
	private int bulletsLeft;
	private int numMags;

	public MachineGun(int numMags) {
		this.numMags = numMags;
	}

	@Override
	public void fire(int timesToFire) {
		
		if (numMags > 0) {
			if (bulletsLeft == 0 ) {
				reload();
			}
			for (int i = 0; i < timesToFire && bulletsLeft > 0; i++) {
				System.out.println("Bullet shot.");
				bulletsLeft--;
			}
		} else {
			System.out.println("Out of mags.");
		}
	}

	@Override
	public void reload() {
		if(bulletsLeft == 0){
		System.out.println("Weapons system reloaded.");
		bulletsLeft = 30;
		numMags--;
		System.out.println("Mags left: "+numMags);
		}
		else{
			System.out.println("Your machine gun appears to be alright and loaded with:     "+bulletsLeft);
		}
	}

}
```
and here is `LaserGun`:
```
public class LaserGun implements WeaponStrategy {
	private int heatCapacity;
	private boolean notOverHeated;
	
	public LaserGun(int heatCapacity){
		this.heatCapacity = heatCapacity;
		this.notOverHeated = true;
	}
	@Override
	public void reload() {
		System.out.println("Laser gun does not need to reload.");
		if(notOverHeated == false){
			System.out.println("However your laser gun has overheated. Cooling weapon.");
			notOverHeated = true;
		}
	}

	@Override
	public void fire(int timesToFire) {
		int heat = 0;
		for (int i = 0; i < timesToFire && notOverHeated; i++){
			System.out.println("Laser gun fired.");
			heat++;
			if(heat >= heatCapacity){
				notOverHeated = false;
				System.out.println("Laser gun overheated.");
			}
		}
	}
}
```
Both implement the same interface but have different implementations. The `SuperSoldier` doesn't know the difference:
```
public class SuperSoldier implements Weaponized{
	private WeaponStrategy weapon;
	private Random random;
	public SuperSoldier(WeaponStrategy weapon, Random random){
		this.weapon = weapon;
		this.random = random;
	}
	
	@Override
	public void shoot() {
		weapon.fire(random.nextInt(30));
	}

	@Override
	public void checkWeapon() {
		weapon.reload();
		
	}
```
The Strategy pattern makes a good case for composition over inheritance. The code is much less confusing and more extendable than if I had made a `LaserGunSoldier` AND a `MachineGunSoldier`. Currently, if I wished to add a new weapon I would simply write a new object the implements the `WeaponStrategy` interface and I'd be set. The Strategy pattern overall seems like a pretty natural facet of OOP style.

# Template
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.template

## What is it?
The template pattern defines a concrete method in an abstraction that defines some algorithm. The algorithm contains method calls that are overridden by subclasses so that subclasses can vary the implementation of the algorithm.

## NG
Here we have a `PizzaArtisan`:
```
public abstract class PizzaArtisan {

	public void makeThePizza(){
		acquireIngredients();
		makeDough();
		topBase();
		bakePizza();
	}
```
The method `makeThePizza()` defines the steps of the algorithm for creating a pizza. The entirety of the implementation of the algorithm is left to subclasses. For example:
```
public class CafeteriaWorker extends PizzaArtisan {

	@Override
	public void acquireIngredients() {
		System.out
				.println("The cafeteria worker begrudgingly walks over to the freezer and extracts a sizeable packet name: \"Pizza Kit\"");

	}

	@Override
	public void makeDough() {
		System.out
				.println("The cafeteria worker pulls out the rock-hard dough base and places it on a plate.");

	}
...
```
`CafeteriaWorker` is a subclass the implements the methods required by the algorithm. While this implementation is extremely dumb (i.e. just a bunch of sysouts), it is easy to see that each one of these methods can vary from subclass to subclass and ultimately result in different Pizzas.

# Visitor
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.behavioral.visitor

## What is it?
The visitor pattern allows for easy extension of functionality in a given object with a method that accepts a `Visitor` object. The `Visitor` object uses the state of the given object to perform whatever operations it implements, thereby extending the functionality of the given object. A `Visitor` can potentially break encapsulation.

## NG
An `Orc` and a `Human` meet and initiate combat. Each implements the interface `Humanoid` in a pretty much identical fashion:
```
public interface Humanoid {

	void target(Humanoid humanoid);
	void attack();
	void takeDamage(int attackPower);
	void alterAttackPower(int numberToLowerBy);
	void usePower(PowerGiver powerGiver);
	void getStatus();
```
The `PowerGiver` interface serves as the Visitor in the example. The humanoid can call `usePower(PowerGiver)` to grant them a specific stats boost or cast a spell. The visitor pattern requires that each visitor must implement a method that handles each type of element in question. In this case subclasses of `Humanoid`.
```
public interface PowerGiver {

	void usePower(Orc orc);
	
	void usePower(Human human);
```
Let's look at a subclass of `PowerGiver`, `HealingWave`.
```
public class HealingWave implements PowerGiver {

	@Override
	public void usePower(Orc orc) {
		System.out
				.println("Orcs are bound by their blood oath to not using healing magicks.");
	}

	@Override
	public void usePower(Human human) {
		System.out.println("The blood of the human mends broken bones and closes wounds.");
		human.setHealth(human.getHealth()+15);
	}
```
Fairly naive, but gets the point across. Using `HealingWave` we can determine that orcs do not support this functionality with essentially a noop and the humans do indeed heal themselves. We can easily add in other spells/blessings to the `PowerGiver` hierarchy to give humans and orcs powers without ever modifying their source code. As GOF corroborates, this is very useful if `Humanoid` subclasses rarely change or are only ever extended. The visitor pattern saves us on implementing all of these different interfaces in every single `Humanoid` subclass, ultimately resulting in code that isn't directly relevant to the main purpose of the object. 

If we introduce new `Humanoid` subclasses, then each visitor (i.e. `PowerGiver`) we already have should implement methods that take those new subclasses as a parameter. This could be potentially exhausting if `Humanoid` subclasses are added often. Moreover, maintaining the visitor pattern could be exhausting if the internal structure of `Humanoid`s changes often (i.e we take the int health out in favor of a Health object).