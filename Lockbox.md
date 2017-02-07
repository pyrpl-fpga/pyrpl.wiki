Lockbox is the base class for all customizations of lockbox behavior. Any customized lockbox is implemented by defining a class that inherits from Lockbox. The soon-to-be-obsolete class Model and customized classes that derive from it are replaced by Lockbox. This is logical because all relevant model functionality has been migrated into derived InputSignal classes and because the user naturally searches all custom functions in the Lockbox object. 

Each time the Lockbox type (formerly model) is changed, through the API, the GUI or the configfile, a new Lockbox object is created from the corresponding derived class of Lockbox. This ensures that the Lockbox and all its signals are properly initialized. 

To keep the API user-friendly, two things should be done
- since Lockbox inherits from SoftwareModule, we must keep the namespace in this object minimum. That means, we should make a maximum of properties and methods hidden with the underscore-trick. 
- the derived Lockbox object should define a shortcut class object 'sc' that contains the most often used functions. 

The default properties of Lockbox are
- inputs: list or dict of inputs
- outputs: list or dict of outputs
- function lock(setpoint, factor=1)
- function unlock()
- function sweep()
- function calibrate()
- property islocked
- property state

