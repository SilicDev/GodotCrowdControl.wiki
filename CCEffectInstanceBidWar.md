# CCEffectInstanceBidWar

# Class: CCEffectInstanceBidWar
### Inherits: [CCEffectInstance](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstance) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

**Instance of a bid war effect.**

## Description

[CCEffectInstanceBidWar](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstanceBidWar) holds additional information about a bid that was placed on a bid entry of a [CCEffectBidWar](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectBidWar).

## Methods

|   type | signature                |
|-------:|:-------------------------|
|    int | get_bid_amount() `const` |
| String | get_bid_id() `const`     |
| String | get_bid_name() `const`   |

## Method Descriptions

int get_bid_amount() `const`
: Returns the amount bid on the bid entry of this effect.

String get_bid_id() `const`
: Returns the id of the bid entry of this effect.

String get_bid_name() `const`
: Returns the name of the bid entry of this effect.
