StatHub is made up of a few core components:

The Hub (“StatHub”)
* Manages all stats and containers
* Provides many helper functions and extensions

Stat Containers (“StatContainer”)
* Should be used to store all stats
  * Required to interface with the Hub

Stats (“Stat”)
* Each contains functionality that returns a float value using a base value that has modifiers applied to it
  * Base value calculations may vary depending on the type of stat or its settings
* Implemented types:
  * Simple (“SimpleStat”)
    * Base value is selected in the inspector
  * Expression (“ExpressionStat”)
    * Base value is determined by an expression created in the inspector
      * May take other stats as inputs for the expression