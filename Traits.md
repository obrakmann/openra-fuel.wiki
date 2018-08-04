# Trait documentation

This documentation is aimed at modders. It displays all traits with default values and developer commentary. Please do not edit it directly, but add new `[Desc("String")]` tags to the source code. This file has been automatically generated for version playtest-20180729-1 of the OpenRA Fuel Plugin.

* [OpenRA.Mods.Fuel.Traits](#openramodsfueltraits)
  * [Refuelable](#refuelable)
  * [Fueltank](#fueltank)
  * [FuelStorage](#fuelstorage)
  * [FuelGenerator](#fuelgenerator)
  * [NeedsFuel](#needsfuel)
  * [RefuelsUnits](#refuelsunits)
  * [RefuelsUnitsNear](#refuelsunitsnear)
  * [FuelBar](#fuelbar)

## OpenRA.Mods.Fuel.Traits

### Refuelable
This actor can be refueled.

Requires traits: [`Fueltank`](#fueltank), [`NeedsFuel`](#needsfuel).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RefuelActors</td><td></td><td>Collection of String</td><td>List of actor types at which this actor can refuel. </td></tr>
</table>

### Fueltank
This actor stores fuel. Also used for a player's global fuel reserve.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Capacity</td><td>0</td><td>Integer</td><td>Total capacity of the fuel tank. </td></tr>
<tr><td>EmptyOnCreation</td><td>False</td><td>Boolean</td><td>Determines whether the tank should be empty when the actor is created. </td></tr>
<tr><td>LowFuelWarning</td><td>20</td><td>Integer</td><td>Low fuel warning threshold (in percent). </td></tr>
<tr><td>LowOnFuelConditions</td><td></td><td>Collection of String</td><td>These conditions are granted when the actor is low on fuel. </td></tr>
</table>

### FuelStorage
Used to store the player's global fuel reserves.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Capacity</td><td>0</td><td>Integer</td><td>Capacity of this fuel storage. </td></tr>
</table>

### FuelGenerator
Converts resources into fuel. Fuel is either deposited into an actor's own 
fueltank or a player's global fuel reserve.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FuelPerInterval</td><td>1</td><td>Integer</td><td>Amount of fuel generated per interval. </td></tr>
<tr><td>CostPerInterval</td><td>1</td><td>Integer</td><td>The cost of producing fuel per interval. The will be no reimbursement for partial fuel batches (when total capacity is exceeded). </td></tr>
<tr><td>Interval</td><td>25</td><td>Integer</td><td>Fuel generation interval in ticks. </td></tr>
<tr><td>UseFuelReserve</td><td>True</td><td>Boolean</td><td>Add generated fuel to the player's global fuel reserve instead of the actor's own fueltank. </td></tr>
</table>

### NeedsFuel
This actor needs fuel to move.

Requires trait: [`Fueltank`](#fueltank).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Consumption</td><td>1</td><td>Integer</td><td>Fuel consumption per cell-to-cell movement. </td></tr>
<tr><td>ConsumptionWhileStopped</td><td>0</td><td>Integer</td><td>The amount of fuel the actor consumes while stopped. Set to 0 to disable. </td></tr>
<tr><td>ConsumptionWhileStoppedInterval</td><td>0</td><td>Integer</td><td>The interval at which a stopped actor consumes fuel (in ticks). </td></tr>
<tr><td>ShowTooltip</td><td>True</td><td>Boolean</td><td>Adds range information to the actor's tooltip if set to true. </td></tr>
<tr><td>KillOnOutOfFuel</td><td>False</td><td>Boolean</td><td>Kill the actor when it runs out of fuel. </td></tr>
<tr><td>KillOnOutOfFuelDelay</td><td>0</td><td>Integer</td><td>Time (in ticks) for how long the actor can survive without fuel. </td></tr>
<tr><td>OutOfFuelCondition</td><td></td><td>String</td><td>Condition to grant when the actor is out of fuel. </td></tr>
</table>

### RefuelsUnits
Refuels units with the `Refuelable` trait and which are located on top of this actor.

Requires trait: [`Building`](#building).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FuelPerTransfer</td><td>1</td><td>Integer</td><td>The amount of fuel transferred to the recipient per interval. </td></tr>
<tr><td>TransferInterval</td><td>1</td><td>Integer</td><td>Refuel transfer interval (in ticks). </td></tr>
<tr><td>RefuelOffset</td><td>0,0</td><td>2D Cell Vector</td><td>Offset relative to the building's top-left where the actor needs to be to receive fuel. </td></tr>
<tr><td>UseFuelReserve</td><td>True</td><td>Boolean</td><td>Retrieve fuel from the player's global fuel reserve instead of the actor's own fueltank. </td></tr>
</table>

### RefuelsUnitsNear
Refuels units with the `Refuelable` trait within a certain range.

Requires trait: [`Fueltank`](#fueltank).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FuelPerTransfer</td><td>1</td><td>Integer</td><td>The amount of fuel transferred to the recipient per interval. </td></tr>
<tr><td>TransferInterval</td><td>1</td><td>Integer</td><td>Refuel transfer interval (in ticks). </td></tr>
<tr><td>Range</td><td>1c0</td><td>1D World Distance</td><td>Range in which actors are close enough to receive fuel. </td></tr>
<tr><td>RefuelWhileMoving</td><td>False</td><td>Boolean</td><td>When this is set to false, actors transferring fuel must not move. </td></tr>
<tr><td>RefuelMovingActors</td><td>False</td><td>Boolean</td><td>When this is set to false, actors receiving fuel must not move. </td></tr>
<tr><td>ShowRangeCircle</td><td>True</td><td>Boolean</td><td>Draw range circle when this is set to true. </td></tr>
<tr><td>RangeCircleColor</td><td>EE82EE</td><td>Color (RRGGBB[AA] notation)</td><td>Color of the range circle. </td></tr>
</table>

### FuelBar
Visualizes the fuel capcity of an actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Color</td><td>EE82EE</td><td>Color (RRGGBB[AA] notation)</td><td></td></tr>
<tr><td>UseFuelReserve</td><td>False</td><td>Boolean</td><td>Use the player's global fuel reserve instead of the actor's own fueltank. </td></tr>
</table>
