## Introduction

The simulator blocks allow you to use the Analytics Builder inside Cumulocity to quickly create signals that simulate the physical behavior of real systems without defining each data point individually. The simulator blocks use signals like sine waves that can be combined with other signals to create more complex signals. A process control block allows for the time-based switching between different signals to, for example, trigger faulty behavior.

The documentation of the individual blocks is available in Analytics Builder. The following guide explains how to get started building your own simulator.

## Deploy the simulator blocks

## Build you own simulator

### Step #1 - Pulse Generator
To run a model, Analytics Builder needs to be triggered by a signal. Typically, that signal is the arrival of a measurement, event or alarm in Cumulocity. For a simulator a trigger is required as well and that trigger needs to be related to the device to which the output of the simulator should be written.

To get started, select the device you want to use as the simulator as input and select the "Interval Pulse Generator" as the block type. This is a block coming with the simulator package that creates a pulse in a user-defined interval:



### Step #2 - Create a sine wave & write a measurement

### Step #3 - Combine signals

### Step #4 - Approximate Waveform

### Step #5 - Use Process Control 

### Step #6 - Additional Blocks

Simulator Blocks
* Approximate Waveform Generator
* Constant
* Interval Pulse Generator
* Process Control
* Random
* Wave Form Generator

