# CrowdControl

# Class: CrowdControl
### Inherits: [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

**Handles the communication with the Crowd Control API and manages [CCEffects](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffect).**

## Description

The [CrowdControl](https://github.com/SilicDev/GodotCrowdControl/wiki/CrowdControl) singleton allows the managing of the game session and effects.

## Properties

| type | name                    | default |
|-----:|:------------------------|:--------|
| bool | auto_starting_session   | false   |
| bool | paused                  | false   |
| bool | staging                 | false   |

## Methods

|                                                                        type | signature                                                                                                |
|----------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------------------|
|                                                                        void | close()                                                                                                  |
|                                                                       Error | connect_to_crowd_control()                                                                               |
|     [CCEffect](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffect) | get_effect(effect_id: StringName)`const`                                                                 |
| [StreamUser](https://github.com/SilicDev/GodotCrowdControl/wiki/StreamUser) | get_streamer_user() `const`                                                                              |
|                                                                        bool | is_connected_to_crowd_control() `const`                                                                  |
|                                                                        bool | is_session_active() `const`                                                                              |
|                                                                        void | login(platform: [Platform](#Platform))                                                                   |
|                                                                        void | pause_effect(effect: [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed))  |
|                                                                        void | reset_effect(effect: [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed))  |
|                                                                        void | resume_effect(effect: [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed)) |
|                                                                        void | start_session()                                                                                          |
|                                                                        bool | stop_effect(effect: [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed))   |
|                                                                        void | stop_session()                                                                                           |
|                                                                        void | test_effect(effect: [CCEffect](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffect))             |
|                                                                        void | test_effect_remotely(effect: [CCEffect](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffect))    |

## Signals

authenticated()
: Emitted when the client is authenticated with Crowd Control.

coins_exchanged(amount: int, exchanger: [StreamUser](https://github.com/SilicDev/GodotCrowdControl/wiki/StreamUser))
: Emitted when a user receives coins.

connected()
: Emitted when the client connected successfully to Crowd Control, but before it is authenticated.

connecting()
: Emitted when the client attempts to connect to Crowd Control.

connection_errored(err: Error)
: Emitted when any error occurs with the connection between Godot and Crowd Control. Use `err` to determine what went wrong.

disconnected()
: Emitted when the client is disconnected from Crowd Control for any reason.

effect_dequeued(id: String, result: [EffectResult](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffect#EffectResult))
: Emitted when an effect is removed from the internal queue.

effect_paused(effect: [CCEffectInstanceTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstanceTimed))
: Emitted when an effect was paused.

effect_queued(effect: [CCEffectInstance](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstance))
: Emitted when an effect is added to the internal queue.

effect_requested(effect: [CCEffect](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffect))
: Emitted when the client receives a request to add an effect to the internal queue.

effect_reset(effect: [CCEffectInstanceTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstanceTimed))
: Emitted when an effect is restarted.

effect_resumed(effect: [CCEffectInstanceTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstanceTimed))
: Emitted when an effect is resumed.

effect_started(effect: [CCEffectInstanceTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstanceTimed))
: Emitted when an effect is started.

effect_stopped(effect: [CCEffectInstanceTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstanceTimed))
: Emitted when an effect is stopped.

effect_triggered(effect: [CCEffectInstance](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectInstance))
: Emitted when an effect is triggered.

message_display_requested(message: String, duration: float, icon: Texture2D)
: Emitted when a message should be displayed. `duration` is the duration in seconds the message should be displayed for. `icon` is an optional texture to display with the message.

session_started()
: Emitted when the client successfully started a game session.

session_stopped()
: Emitted when game session was stopped.

## Enumerations

### Platform
- TWITCH = 0
- YOUTUBE = 1
- DISCORD = 2

## Property Descriptions

bool paused `[default: false]`
: set_paused(value) `setter`
: is_paused() `getter`

If `true` the Crowd Control client will be paused. It will also pause any running effects.

If `"crowd_control/common/use_scene_tree_pause"` is `true` this will match [SceneTree.paused](https://docs.godotengine.org/en/stable/classes/class_scenetree.html#class-scenetree-property-paused).

If `"crowd_control/common/process_mode"` is not `"Internal"` this is superceded by Godot's pause handling.

bool staging `[default: false]`
: set_staging(value) `setter`
: get_staging() `getter`

If `true` the client will connect to the staging server on session start.

## Method Descriptions

void close()
: Stops a running session and disconnects from Crowd Control.

Error connect_to_crowd_control()
: Connects to Crowd Control. If `auto_starting_session` is `true` a Crowd Control session is started as soon as the connection is established.

[CCEffect](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffect) get_effect(effect_id: StringName) `const`
: Returns the registered effect with the id `effect_id`. If no effect with that id is registered it returns `null` instead.

[StreamUser](https://github.com/SilicDev/GodotCrowdControl/wiki/StreamUser) get_streamer_user() `const`
: Returns the data of the user used to authenticate the client.

bool is_connected_to_crowd_control()
: Returns `true` if the program is currently connected to Crowd Control.

bool is_session_active()
: Returns `true` if a Crowd Control session is currently running.

void login(platform: [Platform](#Platform))
: Attempts to login using `platform` for authentication. The player will be redirected to a login page. Once the response is received a session can be started.

void pause_effect(effect: [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed))
: Pauses any running instance of `effect`, stopping it from being updated and effecting the game.

void reset_effect(effect: [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed))
: Resumes any paused instance of `effect`.

void restart_effect(effect: [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed))
: Restarts any instance of `effect`, setting its duration back to full.

void start_session()
: Starts a game session, registering all effects stored in the [CCEffectEntries](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectEntries) at `crowd_control/common/effects`.

bool stop_effect(effect: [CCEffectTimed](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffectTimed))
: Stops any instance of `effect`, ending it immediatedly. 

void stop_session()
: Stops a running game session.

void test_effect(effect: [CCEffect](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffect))
: Tests an effect by calling its trigger function.

void test_effect_remotely(effect: [CCEffect](https://github.com/SilicDev/GodotCrowdControl/wiki/CCEffect))
: Tests an effect by requesting it from the API. Use this to debug issues with receiving effects from the extension.