# A proposal for a uniformized API for acquisition modules (Scope, SpecAn, NA)

Acquisition modules have 2 modes of operation: the synchronous (or blocking) mode, and the asynchronous (or non-blocking mode). The working principle in synchronous mode is the following:

1. setup(**kwds): kwds can be used to specify new attribute values (otherwise, the current values are used)
2. curve(): returns a curve (numpy arrays). The function only returns 
 to call the setup function to launch the acquisition, 

Create a sub-object of the instrument that only deals with asynchronous acquisition: scope.run.single(), scope.run.stop(), scope.run.avg, scope.run.data_averaged.
I tend to favor the second option. A tentative API would be:

"""
public methods
--------------
 - single(): performs an asynchronous acquisition of avg curves. The function could return a promise of the result: an object with a ready() function, and a get() function that blocks until data is ready.
 - continuous(): continuously acquires curves, and performs a moving average over the avg last ones.
 - pause(): stops the current acquisition without restarting the averaging
 - stop(): stops the current acquisition and restarts the averaging.
 - save_curve(): saves the currently averaged curve (or curves for scope)

 Public attributes:
 ------------------
 - curve_name: name of the curve to create upon saving
 - avg: number of averages (not to confuse with averaging per point)
 - data_last: array containing the last curve acquired
 - data_averaged: array containing the current averaged curve
 - current_average: current number of averages
"""

I believe it is not crazy to use this API even in non-GUI mode, so it's only behind the signals that I would detect if the widget is visible or hidden to prevent unnecessary display of curves (If we want to go for this optimization, we need to make sure the curve is updated once the widget becomes visible again).