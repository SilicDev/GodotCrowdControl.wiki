# CCEffectInstanceParameters

# Class: CCEffectInstanceParameters
### Inherits: [CCEffectInstance](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstance) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

**An instance of an effect with parameters**

## Description

[CCEffectInstanceParameters](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstanceParameters) holds additional information about the parameter data sent with a redeemed [CCEffectParameters](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectParameters).

## Methods

|              type | signature                           |
|------------------:|:------------------------------------|
|            String | get_option_name(id: String) `const` |
|           Variant | get_parameter(id: String) `const`   |
| PackedStringArray | get_parameter_names() `const`       |

## Method Descriptions

String get_option_name(id: String) `const`
: Returns the name of the selected option for the parameter `id`.

Variant get_parameter(id: String) `const`
: Returns the value of the parameter `id`.

PackedStringArray get_parameter_names() `const`
: Returns the names of the parameters of the effect.
