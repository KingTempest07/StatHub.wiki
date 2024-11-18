The StatHub plugin is made up of a few core components:

The Hub (“StatHub”)
* Static class
* Manages all stats and containers
* Provides many helper functions and extensions

Stat Containers (“StatContainer”)
* Inherits Node
* Should be used to store all stats
  * Required to interface with the Hub

Stats (“Stat”)
* Inherits Node; abstract
* Each contains functionality that returns a float value using a base value that has modifiers applied to it
  * Base value calculations may vary depending on the type of stat or its settings
* Implemented types:
  * Simple (“SimpleStat”)
    * Base value is selected in the inspector
  * Expression (“ExpressionStat”)
    * Base value is determined by an expression created in the inspector
      * May take other stats as input variables for the expression

Stat Modifiers (“StatModifier”)
* Inherits Resource; abstract
* Used to create instances of itself that modify input values based on their type and settings
  * Implemented to work with stats via attachment, modifying the base value with the first modifier then using the output value from that for the next modifier’s input
* Implemented types:
  * Simple (“SimpleModifier”)
    * Can choose between flat or percent additive modes
  * Expression (“ExpressionModifier”)
    * Similarly to expression stats, you can make a custom expression to determine the output value. However, you may not use stats or other modifiers, rather the input value and the instance’s level are used as input variables.

Stat Modifier Instances (“StatModifierInstance”)
* An object of a given stat modifier that can be attached to a stat
* Stores the parent modifier and the current level of the instance
  * The level is the “effectiveness” or “strength” of the instance. It is/may be used in modification calculations.

Global Modifiers (“GlobalModifier”)
* Readonly struct