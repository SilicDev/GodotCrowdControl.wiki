# CCEffectEntries

# Class: CCEffectEntries
### Inherits: [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

**A collection of Crowd Control effects**

## Description

[CCEffectEntries](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectEntries) are the main way to register effects with the [CrowdControl](https://github.com/SilicDev/GodotCrowdControl/wiki/CrowdControl) singleton. At the beginning of a session, the resource specified in the `"crowd_control/common/effects"` project settings is loaded.

## Properties

|            type | name    | default |
|----------------:|:--------|:--------|
| Array[CCEffect] | effects | []      |

## Methods

|       type | signature              |
|-----------:|:-----------------------|
|     String | get_manifest() `const` |

## Property Descriptions

Array[CCEffect] effects `[default: []]`
: The effects stored in this collection.


## Method Descriptions

String get_manifest() `const`
: Returns the JSON manifest of the effect collection.