Two concepts are central to almost any object in the API: Attributes and Modules. 

Attributes are essentially variables witch are automatically synchronized between a number of devices, i.e. the value of an FPGA register, a config file to store the last setting on the harddisk, and possibly a graphical user interface. 

Modules are essentially collections of attributes that provide additional functions to usefully govern the interaction of the available attributes. 

It is recommended to read the definition of these two classes, but we summarize the way they are used in practice by listing the important methods:

`class SoftwareModule (identical to BaseModule at the moment)`
- setup_attributes: list of all attributes that are saved in the config file and that are accessible via setup(**kwds)
- gui_attributes: list of all attributes that will appear in the gui
- callback_attributes: list of attributes. When one of these is changed, 

- `init_module()`: initializes the module at startup. During this initialization, attributes can be initialized without overwriting config file values. Practical to use instead of `__init__` to avoid calling `super().__init__()` 
- `_setup()`: sets up the module before a measurement. The metaclass of the module autogenerates a function like this:
```def setup(self, **kwds):  
    """ *** docstring of function _setup ***  
    *** for attribute in self.setup_attributes:  
    print-attribute-docstring-here ****  
    """  
    self.set_setup_attributes(kwds)  
    return self._setup()```
- what else must be said?
- pyrpl: reference to the Pyrpl object
- 


`class Attribute`: 
???