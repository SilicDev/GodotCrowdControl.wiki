# CCEffectInstanceTimed

# Class: CCEffectInstanceTimed
### Inherits: [CCEffectInstance](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstance) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

**An instance of a timed effect.**

## Description

[CCEffectInstanceTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstanceTimed) holds information about the state of a running [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed).

## Methods

|                                                                              type | signature                   |
|----------------------------------------------------------------------------------:|:----------------------------|
| [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed) | get_effect_timed() `const`  |
|                                                                             float | get_end_time() `const`      |
|                                                                             float | get_time_left() `const`     |
|                                                                              bool | is_active() `const`         |
|                                                                              bool | is_paused() `const`         |
|                                                                              bool | should_be_running() `const` |

## Method Descriptions

[CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed) get_effect_timed() `const`
: Shortcut to get the result of `get_effect()` as [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed).

float get_end_time() `const`
: Returns the time at which this effect will be stopped and removed from the queue.

float get_time_left() `const`
: Returns the time left before the effect ends.

bool is_active() `const`
: Returns if the effect is currently active.

bool is_paused() `const`
: Returns if the effect was paused.

bool should_be_running() `const`
: Returns `true` if the effect should be running.
