# Developer Documentation

**What this is:** This page serves as documentation to future/current developers in order to explain the different modules and components of this application and how they integrate together. This reference has mostly been broken down by the interfaces, or screens of the application, and their sub-components. The reason for this being that there are only four main screens (including the main menu) and each has its own specific modules that are mostly exclusive to the other screens (in the cases where this does not hold true an extrapolation of the different uses of the module for each respective screen will be given). Another section will be given for generic components not used specifically by any screen.

**What this is not:** This page does not serve as a guide to how a developer can setup their environment in order to begin development on this project. For that you can head over to the [installation instructions](https://github.com/MockCode/MockCode/wiki/Installation-Instructions) page.

***

## Table of Contents
* [Select Mode Screen](#Select-Mode-Screen)
* [Controller Screen](#Controller-Screen)
* [Monitor Screen](#Monitor-Screen)
* [Patient Face Screen](#Patient-Face-Screen)

## Select Mode Screen
This screen serves as the entry point for the application, and the main menu to decide which screen you would like to navigate to. It also serves as the instantiation point of the _network component_ to which all communication with other devices is designated.
* ### Network Component (components/network.js)
    * This component has no interface and serves to construct the _Google Nearby API_ object, contained in the redux global state, upon entering the application.
    * It also enables event listeners to handle application state (background, active, etc.) and network state, so that certain actions can be taken when changes to these states occur.
    * There is also some logic to keep track of timestamps to ensure correct ordering of received messages over the network.
* ### PeerList (components/PeerList/)
    * This component serves as the list on the main menu to track nearby devices that are currently running MockCode as well
    * It simply displays the devices passed into it by the _Select Mode Screen_ in a flat list
## Controller Screen
* ### VitalSlider
    * #### WaveFormCollapsible
    * #### WaveFormSelector
* ### FaceButtonList

## Monitor Screen
* ### PresetChangerArrow
* ### MONITOR_PRESETS

## Patient Face Screen