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

# Composite
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.structural.composite

## What is it?
The composite pattern defines an interface for classes and compositions of those classes. The same method that is called on a class is called on the composition of classes. The composition of classes simply calls the same method on its leaf or composition class children. More simply, you create methods that can be called universally between leaf classes and compositions (e.g. call draw() on a triangle object composed of line objects that also implement the draw() function).

## NG
An `AbstractSlime` class is defined with abstract methods for `add`, `remove`, `split`, and `devour`. A class called `SlimeGroup` stores a list of `AbstractSlime` objects and implements the aforementioned methods. An example of a leaf class would be `RedSlime` which implements the `AbstractSlime` methods or provides a null or default implementation for one of the inherited methods that don't apply (e.g. getSlimes() returns null since it is a leaf). So what's the point? Let's look at some implementation in `SlimeGroup`.

```
	@Override
	public void devour(AbstractSlime slime) {
			for (AbstractSlime mySlime : slimes) {
				mySlime.devour(slime);
			}
	}
```
This simply calls the same method, but implemented in one of the other subclasses of `AbstractSlime` which may indeed be another instance of `SlimeGroup`. Let's look at `GreenSlime`'s implementation.

```
	@Override
	public void devour(AbstractSlime slime) {
		if (slime.getSlimes() == null) {
			if (slime instanceof GreenSlime) {
				System.out.println("GreenSlime was able to devour GreenSlime.");
				size++;
				slime.getParent().remove(slime);
			}
		}
		else{
			for(AbstractSlime theirSlime: slime.getSlimes()){
				devour(theirSlime);
			}
		}
	}
```
As you see, it implements the same method defined in `AbstractSlime`. The first conditional checks if the slime being devoured is a composite or leaf. If it is a leaf and an instanceof `GreenSlime` (i.e. our `GreenSlime` can absorb it), then we increment our size variable and detach the slime from its parent. 

This implementation may look complex, but as client using it at a high level it is dead simple.
```
		SlimeGroup group1 = new SlimeGroup();
		AbstractSlime blue1 = new BlueSlime();
		AbstractSlime red1 = new RedSlime();
		AbstractSlime green1 = new GreenSlime();
		group1.add(blue1);
		group1.add(red1);
		group1.add(green1);
		
		System.out.println("group1 has : "+group1.getSlimes().size());

		SlimeGroup group2 = new SlimeGroup();
		AbstractSlime blue2 = new BlueSlime();
		AbstractSlime red2 = new RedSlime();
		AbstractSlime green2 = new GreenSlime();
		group2.add(blue2);
		group2.add(red2);
		group2.add(green2);
		
		group1.add(group2);
		System.out.println("group1 has : "+group1.getSlimes().size());

		SlimeGroup group3 = new SlimeGroup();
		AbstractSlime blue3 = new BlueSlime();
		AbstractSlime red3 = new RedSlime();
		AbstractSlime green3 = new GreenSlime();
		group3.add(blue3);
		group3.add(red3);
		group3.add(green3);
		
		group1.devour(group3);
```
We can rely on our compositional structure to handle the logic appropriately no matter how many composites or leaves we add. This is neat because we can add new behaviors based on composite data as long as we adhere to the same interface. For example, we could add another subtype called `PurpleSlime` which can be split into a `RedSlime` and a `BlueSlime`, but has a unique implementation of `devour(AbstractSlime)` which can devour either `RedSlime` or `BlueSlime`. 

# Decorator
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.structural.decorator

## What is it?
Add new functionality to classes without the verbosity of multiple subclasses for each combination. Boils down to giving a decorator class a reference to the component class while forcing the decorator class to implement the same interface as the component class. The decorator class, being the same type of the component, can be passed to other decorators and thus add new functionality. More often than not a method in a decorator class will call the same method on the component it references (i.e. `alien.defend()`) and then perform some action after the call in the component completes (i.e. `alien.gasCloud()`).

## NG
This implementation has space marines Jeb and Bob fighting aliens in a corridor. One of the aliens spent some time in the `AlienEvolutionChamber` (i.e. factory for decoration) and has evolved (i.e. decorated itself) to produce noxious gas when it is defending or running and to shoot spikes when it attacks. The other alien is a simple grunt without these evolutionary traits.

Let's look at `AlienImpl` which implements `Alien`.
```
public class AlienImpl implements Alien {
	private int health;
	private int attackPower;

	public AlienImpl(int health, int attackPower) {
		this.health = health;
		this.attackPower = attackPower;
	}

	@Override
	public void attack(SpaceMarine spaceMarine) {
		System.out.println("Clawed space marine for: " + attackPower
				+ " damage.");
		spaceMarine.handleDamage(attackPower);
	}

	@Override
	public void defend() {
		System.out.println("Alien took defensive stance.");

	}
...
```
Pretty simple. It implements an interface with some methods. It has a constructor which takes some int fields. 
Let's look at a decorator class `SpikeEvolution`.
```
public class SpikeEvolution implements Alien {
	private Alien alien;
	private int spikeAttackPower;
	public SpikeEvolution(Alien alien, int spikeAttackPower){
		this.alien = alien;
		this.spikeAttackPower = spikeAttackPower;
	}
	@Override
	public void attack(SpaceMarine spaceMarine) {
		System.out.println("Alien shot spikes at the marine for: "+spikeAttackPower+" damage");
		spaceMarine.handleDamage(spikeAttackPower);	
	}

	@Override
	public void defend() {
		alien.defend();
	}
...
```
Also deceptively simple. It implements `Alien` which means three things:
One, it may be decorated with more functionality. 
Two, it implements some `Alien` methods by calling the same method on its `Alien` field reference. 
Three, additional functionality (normally) needs to be called from the implementation of `Alien` methods

In the constructor we see that it sets up the reference to the undecorated `Alien` and also adds a `spikeAttackPower` field. The attack method implementation, the part that is decorated, increases the attack power of the alien. In a game or some such we might take the time to implement a long range attack versus its normal short range attack.

I used a factory, `AlienEvolutionChamber`, to store these evolutions and their configurations.
```
...
public Alien noxiousGasEvolution(Alien alien){
	return new NoxiousGasEvolution(alien, 15);
}
	
public Alien spikeEvolution(Alien alien){
	return new SpikeEvolution(alien, 15);
}
...
```

And called in `main` like this:
```
Alien evolvedAlien = new AlienImpl(120, 10);
evolvedAlien = chamber.noxiousGasEvolution(evolvedAlien);
evolvedAlien = chamber.spikeEvolution(evolvedAlien);
```

The decorator pattern seems pretty powerful, but it also seems like it could be hard to maintain and debug if it contains a lot of complex logic, isn't organized, and/or isn't well documented. For example, in my first commit I forgot to make a decorator class' `run()` method call `alien.run()` and instead accidentally made it call `alien.defend()`.

# Facade
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.structural.facade

## What is it?
The facade structural pattern decouples a client from subsystems via an intermediary object. The intermediary object implements methods which hide details of implementation from a client via high level functions that use subsystems. On the other hand the intermediary object does NOT hide the subsystems in case the client wishes to use the subsystems directly.

##NG
This implementation has a `Customer` ordering a `Sandwich` from a `SandwichShop` via the menu aka `SandwichShopFacade`. There are many facets to the `SandwichShop`. 

Ingredients are procured from scratch via roles: `Butcher`, `Baker`, `Gardener`, `Fromager`.

The chef uses these ingredients to cook things such as meatballs: `SousChef`

The `Assembler` uses all of the ingredients (cooked or not ) to make sandwiches.

`SandwichShopFacade` hides these details from `Customer` by providing methods of obtaining common sandwiches like `VeggieSandwich`. Here is an example:
```
	public Sandwich orderVeggieSandwich(){
		fromager.makePepperJack();
		PepperJack pepperJack = fromager.getPepperJackStock().remove(0);
		gardener.pickLettuce();
		gardener.pickTomatoes();
		gardener.pickOlives();
		Lettuce lettuce = gardener.getLettuceStock().remove(0);
		Tomato tomato = gardener.getTomatoStock().remove(0);
		Olive olive = gardener.getOliveStock().remove(0);
		baker.bakeWholeWheatBread();
		WholeWheat bread = baker.getWholeWheatStock().remove(0);
		return assembler.makeVeggieSandwich(tomato, olive, lettuce, pepperJack,bread);
	}
```
In a more sophisticated system there may be database calls, processing, rest api calls, etc. The message is clear, the `Customer` doesn't have to know the details of each subsystem in order to obtain a `Sandwich`. However a facade implementation will also include ways to retrieve these subsystems for client use. In pure Java, this is just providing getters for the private fields in `SandwichShopFacade`. In order to support this concept more fully a `Sandwich` builder would likely need to be created and some of the plain factory methods we see would have to be refactored to use the `SandwichBuilder` instead.

Overall the concept of a Facade is fairly simple. Beginner programmers have probably already implemented something very close to a Facade after learning about encapsulation. Nevertheless, it is good to have common nomenclature for a common thing.

# Flyweight
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.structural.flyweight

## What is it?
The flyweight structural pattern separates context sensitive state from context insensitive state via shared pool of singletons. This saves storage costs as large and common data is stored once and referenced by context sensitive objects instead of each context sensitive object storing the data redundantly.

## NG
This implementation is a basic realization of tiling in a graphics/game context.

We start with `Texture` which has a dummy implementation.
```
public class Texture {
	private File file;
	private int width;
	private int height;
	public Texture(File file){
		this.file = file;
	}
...
```
The idea is that `Texture` requires a reference to a .jpeg or .png in order to load the graphic in memory. File I/O is expensive so we would like to do this as little as possible (i.e. Don't want to read a file on every `new` call). This is one of the primary usecases for using the flyweight pattern.

Next we have `EnvironmentBlock` which is immutable.
```
public abstract class EnvironmentBlock {
	protected int movementSpeedModifier;
	protected int visibilityModifier;
	protected EnvironmentType environmentType;
	protected Texture texture;
	public EnvironmentBlock(int movementSpeedModifier, int visibilityModifier, Texture texture){
		this.movementSpeedModifier = movementSpeedModifier;
		this.visibilityModifier = visibilityModifier;
		this.texture = texture;
	}
...
```
An object of this type will store some common information as well as a reference to the appropriate texture for rendering. We now have another usecase for using the flyweight pattern: storing extra immutable information.

We have several instantiable subtypes. One example is:
```

	protected Snow(int movementSpeedModifier, int visibilityModifier,
			Texture texture) {
		super(movementSpeedModifier, visibilityModifier, texture);
		this.environmentType = EnvironmentType.SNOW;
	}

}
```
We also have a factory for managing all of this state in a persistent manner.
`persistentEnvironmentMap.put(EnvironmentType.SNOW, new Snow(-2, -2, snowTexture));`
We retrieve the singleton via a getter with a key:
```
	public EnvironmentBlock getEnvironmentBlock(EnvironmentType type){
		return persistentEnvironmentMap.get(type);
	}
```
Finally we have a `Tile` class that stores context insensitive data, `EnvironmentBlock` as well as context sensitive data (i.e. position in the game world x and y).
```
public class Tile {
	private int x;
	private int y;
	private EnvironmentBlock environmentBlock;
...
```
Thus for rendering a randomly generated environment the only new information we have to store are the x and y coordinates as well as the pointer to the environment block. An example of a heavyweight application where the flyweight is useful is:
```
	public static void main(String[] args) {
		
		EnvironmentBlockFactory environmentBlockFactory = new EnvironmentBlockFactory();
		environmentBlockFactory.createEnvironmentBlocks();
		List<Tile> tiles = new ArrayList<>();
		Random random = new Random();
		for(int i = 0 ; i < 100000; i++){
			tiles.add(new Tile(random.nextInt(10000), random.nextInt(10000),environmentBlockFactory.getEnvironmentBlock(EnvironmentType.BRUSH)));
		}
		
		for(int i = 0 ; i < 100000; i++){
			tiles.add(new Tile(random.nextInt(10000), random.nextInt(10000),environmentBlockFactory.getEnvironmentBlock(EnvironmentType.DESERT)));
		}
```
Where we see that used memory could add up very quickly if we weren't using extrinsic state.

This pattern should be used in highly specific situations as it depends on creating singletons in order to save on storage costs. 

# Proxy
The implementation is found in:

src/main/java/omc_design_patterns.design_patterns.structural.proxy

## What is it?
The proxy structural pattern creates an level of indirection between a client and a subject. In implementation, an object is used to store the reference to some other object that may need to be protected from malicious clients or is expensive to fully hydrate. By storing a reference to this object the proxy can protect the subject from malicious clients, prevent expensive operations (e.g. full object hydration via ORM), and provide functions and metadata about the object that is referenced (e.g. reference count, object lock, remote proxy).

## NG
This is probably the simplest implementation in the structural patterns package. There are 3 classes that are quintessential to this implementation: `Client`, `ProtectionProxy`, and `SensitiveData`. The `Client` has an id and wants to access its credit card information held in `SensitiveData`. However, the client cannot directly see the SensitiveData and instead uses the `ProtectionProxy`. `ProtectionProxy` has a method `public SensitiveData getSensitiveData(Client client)` where it checks the client before returning the reference to `SensitiveData` it stores. This way we provide basic security for `SensitiveData` instances via the security checkpoint that is `ProtectionProxy`.
