An asynchronous sleep function is highly desirable to let the GUI loop (at the moment, the Qt event loop) run while pyrpl is waiting for curves from the instruments.

The benchmark can be found in pyrpl/doc/benchmark/timer.ipynb. It was executed on python 3.5 on my windows 10 anaconda system.

We compare 4 different implementations of the sleep function:

# The normal time.sleep function (which is not asynchronous)

Calling time.sleep(delays) with delays ranging continuously from 0 to 5 ms gives the following distribution of measured delay vs requested delay:

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/without_timer/time.sleep.png)

As stated in the doc, sleep never returns before the requested delay, however, it will at most return 1 ms too late.

# Constantly calling APP.processEvents()
    
    from timeit import default_timer
    
    def sleep_pe(delay):
        time0 = default_timer()
        while(default_timer()<time0+delay):
            APP.processEvents()

first comment: we need to use timit.default_timer because time.time has also a precision limited to the closest millisecond.

We then get, as expected an almost perfect correlation between requested delays and obtained delays.

