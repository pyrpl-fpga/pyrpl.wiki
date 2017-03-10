An asynchronous sleep function is highly desirable to let the GUI loop (at the moment, the Qt event loop) run while pyrpl is waiting for curves from the instruments.

The benchmark can be found in pyrpl/doc/benchmark/timer.ipynb. It was executed on python 3.5 on my windows 10 anaconda system.

# Methods compatible with python 2:
We first compare 4 different implementations of the sleep function that are all fully compatible between python 2 and python 3.

## The normal time.sleep function (which is not asynchronous)

Calling time.sleep(delays) with delays ranging continuously from 0 to 5 ms gives the following distribution of measured delay vs requested delay:

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/without_timer/time.sleep.png)

As stated in the doc, sleep never returns before the requested delay, however, it will try its best not to return more than 1 ms too late. Moreover, we clearly have a problem because no qt events will be processed since the main thread is blocked by the current execution of time.sleep: for instance a timer's timeout will only be triggered once the sleep function has returned, this is what's causing freezing of the GUI when executing code in the jupyter console.

## Constantly calling APP.processEvents()

The first work around, is to manually call processEvents() regularly to make sure events are processed while our process is sleeping.

    from timeit import default_timer
    
    def sleep_pe(delay):
        time0 = default_timer()
        while(default_timer()<time0+delay):
            APP.processEvents()

first comment: we need to use timit.default_timer because time.time has also a precision limited to the closest millisecond.

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/without_timer/processEvents.png)

We get, as expected, an almost perfect correlation between requested delays and obtained delays. Some outliers probably result from the OS interrupting the current process execution, or even other events from the GUI loop being executed just before the requested time.

We also see that the CPU load is quite high, even though we don't do anything but waiting for events. This is due to the loop constantly checking for the current time and comparing it to the requested delay.

## Running the QEventLoop locally

A better solution, as advertised [here](https://doc.qt.io/archives/qq/qq27-responsive-guis.html#waitinginalocaleventloop), is to run a new version of the QEventLoop locally:

    def sleep_loop(delay):
       loop = QtCore.QEventLoop()
       timer = QtCore.QTimer()
       timer.setInterval(delay*1000)
       timer.setSingleShot(True)
       timer.timeout.connect(loop.quit)
       timer.start()
       loop.exec() # la loop prend en charge elle-même l'évenement du timer qui va la faire mourir après delay. 

The subtlety here is that the loop.exec() function is blocking, and usully would never return. To force it to return after some time delay, we simply instanciate a QTimer and connect its timeout signal to the quit function of the loop. The timer's event is actually handled by the loop itself. We then get a much smaller CPU load, however, we go back to the situation where the intervals are only precise at the nearest millisecond.

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/without_timer/qeventloop.png)

## The hybrid approach

A compromise is to use a QTimer that will stop 1 ms earlier, and then manually call processEvents for the remaining time. We get at the same time a low CPU load (as long as delay >> 1 ms, which is not completely verified here), and a precise timing.

    def my_sleep(delay):
        tic = default_timer()
        if delay>1e-3:
            sleep_loop(delay - 1e-3)
        while(default_timer()<tic+delay):
            APP.processEvents()

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/without_timer/my_sleep.png)

## Benchmark in the presence of other events

To simulate the fact that in real life, other events have to be treated while the loop is running (for instance, user interactions with the GUI, or another instrument running an asynchronous measurement loop), we run in parallel the following timer:

    from PyQt4 import QtCore, QtGui
    n_calc = [0]
    def calculate():
        sin(rand(1000))
        n_calc[0]+=1
        timer.start()

    timer = QtCore.QTimer()
    timer.setInterval(0)
    timer.setSingleShot(True)
    timer.timeout.connect(calculate)

By looking at how fast `n_calc[0]` gets incremented, we can measure how blocking our sleep-function is for other events. We get the following outcomes (last number "calc/s" in the figure title):

### time.sleep

As expected, time.sleep prevents any event from being processed

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/with_timer/time.sleep.png)

### calling processEvents

40 000 events/seconds.

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/with_timer/processEvents.png)

### running the eventLoop locally

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/with_timer/qeventloop.png)

That's approximately identical

### our custom function

Still more or less identical (but remember that the big advantage compared to the previous version is that in the absence of external events, the CPU load is close to 0).

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/with_timer/my_sleep.png)


# Async programming in python3(.5):

The feature presented here is only compatible with python 3.5+ (by changing slightly the syntax, we could make it work on python 3.4). On the other hand, for python 2: the only backport is the library trollius, but it is not under development anymore, also, I am not sure if the syntax is exactly identical). 

The idea behind async programming in python 3 is to avoid callbacks because they make the code difficult to read. Instead, they are replaced by "coroutines": a coroutine is a function that is declared with the `async def` keyword. Its execution can be stopped and restarted upon request at each `await` statement. This allows not to break loops into several chained timer/signal/slot mechanisms and makes the code much more readable (actually, very close to the corresponding synchronous function). Let's see that on an example:

    %pylab qt # in a notebook, we need the qt event loop to run in the background
    import asyncio
    import scipy.fftpack
    import quamash # quamash allows to use the asyncio syntax of python 3 with the Qt event loop. Not sure how mainstream the library is...
    from PyQt4 import QtCore, QtGui
    import asyncio 
    loop = quamash.QEventLoop()
    asyncio.set_event_loop(loop) # set the qt event loop as the loop to be used by asyncio


    class Scope(object):
        async def run_single(self, avg):
            y_avg = zeros(100)
            for i in range(avg):
                await asyncio.sleep(1)
                y_avg+=rand(100)
            return y_avg

    class SpecAn(object):
        scope = Scope()
    
        async def run_single(self, avg):
            y = zeros(100, dtype=complex)
            for i in range(avg):
                trace = await self.scope.run_single(1)
                y+= scipy.fftpack.fft(trace)
            return y
            
    sa = SpecAn()

    v = asyncio.ensure_future(sa.run_single(10)) # to send a coroutine to the asyncio event loop, use ensure_future, and get a future...

    v.result() # raise InvalidStateError until result is ready, then returns the averaged curve

Wonderful !! As a comparison, the same code written with QTimers (in practice, the code execution is probably extremely similar)
    
    %pylab qt
    import asyncio
    import scipy.fftpack
    import quamash
    from PyQt4 import QtCore, QtGui
    APP = QtGui.QApplication.instance()
    import asyncio
    from promise import Promise
    loop = quamash.QEventLoop()
    asyncio.set_event_loop(loop) 


    class MyPromise(Promise):
        def get(self):
            while self.is_pending:
                APP.processEvents()
            return super(MyPromise, self).get()


    class Scope(object):
        def __init__(self):
            self.timer = QtCore.QTimer()
            self.timer.setSingleShot(True)
            self.timer.setInterval(1000)
            self.timer.timeout.connect(self.check_for_curve)

        def run_single(self, avg):
            self.current_avg = 0
            self.avg = avg
            self.y_avg = zeros(100)
            self.p = MyPromise()
            self.timer.start()
            return self.p

        def check_for_curve(self):
            if self.current_avg<self.avg:
                self.y_avg += rand(100)
                self.current_avg += 1
                self.timer.start()
            else:
                self.p.fulfill(self.y_avg)


    class SpecAn(object):
        scope = Scope()

        def __init__(self):
            timer = QtCore.QTimer()
            timer.setSingleShot(True)
            timer.setInterval(1000)

        def run_single(self, avg):
            self.avg = avg
            self.current_avg = 0
            self.y_avg = zeros(100, dtype=complex)
            p = self.scope.run_single(1)
            p.then(self.average_one_curve)
            self.p = MyPromise()
            return self.p

        def average_one_curve(self, trace):
            print('av')
            self.current_avg+=1
            self.y_avg+=scipy.fftpack.fft(trace)
            if self.current_avg>=self.avg:
                self.p.fulfill(self.y_avg)
            else:
                p = self.scope.run_single(1)
                p.then(self.average_one_curve)

    sa = SpecAn()

... A big piece of shit! I would consider that a strong motivation to support only python 3...

Of course, because the quamash library is just a wrapper translating the new python asynchronous syntax into QTimers, there is no magic on the precision/efficiency side: for instance, the basic coroutine `asyncio.sleep` gives a result similar to "Running a local QEventLoop":

    async def sleep_coroutine(delay):
       await asyncio.sleep(delay)

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/with_timer/asyncio_no_correction.png)


But, obviously, we can play the same trick as before to make a precise enough coroutine:


    async def sleep_coroutine(delay):
       tic = default_timer()
       if delay>0.001:
           await asyncio.sleep(delay - 0.001)
       while default_timer() < tic + delay:
           APP.processEvents()

![](https://github.com/lneuhaus/pyrpl/blob/refactor_register_submoduleattribute/doc/benchmarks/images/with_timer/asyncio.png)
