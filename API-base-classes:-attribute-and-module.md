Two concepts are central to almost any object in the API: Attributes and Modules. 

Attributes are essentially variables witch are automatically synchronized between a number of devices, i.e. the value of an FPGA register, a config file to store the last setting on the harddisk, and possibly a graphical user interface. 

Modules are essentially collections of attributes that provide additional functions to usefully govern the interaction of the available attributes. 

It is recommended to read the definition of these two classes, but we summarize the way they are used in practice by listing the important methods:

`class Module`
- `init_module()`: initializes the module at startup. To be used instead of `__init__` (why dont we keep `__init__` and call `super(type(self), "__init__")` to avoid having to document this?

- `_setup()`: sets up the module before a measurement. Why dont we keep it `setup(**kwargs)` and have it call `super(...)`?

- what else must be said


`class Attribute`: 
???