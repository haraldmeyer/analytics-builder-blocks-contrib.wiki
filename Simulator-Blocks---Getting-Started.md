## Introduction

The simulator blocks allow you to use the Analytics Builder inside Cumulocity to quickly create signals that simulate the physical behavior of real systems without defining each data point individually. The simulator blocks use signals like sine waves that can be combined with other signals to create more complex signals. A process control block allows for the time-based switching between different signals to, for example, trigger faulty behavior.

The documentation of the individual blocks is available in Analytics Builder. The following guide explains how to get started building your own simulator.

## Deploy the simulator blocks

## Build you own simulator

### Step #1 - Pulse Generator
To run a model, Analytics Builder needs to be triggered by a signal. Typically, that signal is the arrival of a measurement, event or alarm in Cumulocity. For a simulator a trigger is required as well and that trigger needs to be related to the device to which the output of the simulator should be written.

To get started, select the device you want to use as the simulator as input and select the **Interval Pulse Generator** as the block type. This is a block coming with the simulator package that creates a pulse in a user-defined interval:

TODO Screenshot

The interval should be small enough to generate a smooth signal but not too small to cause problems. Intervals between 0.1s and 10s are recommended.

### Step #2 - Create a sine wave & write a measurement
As a first simulator let us create a basic sine wave. From the Calculations menu, select the **Waveform Generator** block. Select "Sine" as the generator type and define an appropriate frequency (0.1hz means a whole wave takes 10s to complete) and amplitude (e.g. 5.0):

TODO Screenshot

Select the same device you used for the input also for the output and use the standard **Measurement Output** as an output:

TODO Screenshot

Save and activate the model. In Device Management you should see a sine wave being generated for the defined output:

TODO Screenshot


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

