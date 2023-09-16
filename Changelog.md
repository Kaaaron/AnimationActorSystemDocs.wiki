# Compatible Engine Versions:
UE 5.0 - 5.2: Plugin version 1.14(current)

UE 4.27: Only up to plugin version  1.13.

# Changelog:
## Changes in update 1.14:
**With this update, the Plugin is compatible with Unreal Engine 5.2.**
* Fix unrelated notifies being able to effectively cancel each other
* Fix ActorData/ConstructionData being used when it should have been disabled

## Changes in update 1.13:
**This is the last update compatible with Unreal Engine 4.27.**
* Fix not being available to override Blueprint function to extend SpawnActorBase NotifyState
* Add NotifySpawnActorByClass function to allow spawning from inside NotifyStates derived from AnimNotifyState_SpawnActorBase

## Changes in update 1.12:

* Fix warnings if plugin cannot be found in default plugin folder
* Move settings config to game config

## Changes in update 1.11:

* Add some options to de-clutter the details panel of the notifystates

## Changes in update 1.1:

* Introduced custom project settings to change
    * The default settings for dynamically created mesh components
    * The default AnimActor to allow custom handling of procedurally created components
* Improve documentation