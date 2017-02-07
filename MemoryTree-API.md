In general, Memory Tree is satisfactory. But a number of implementation details make the code that uses the Tree sometimes rather ugly. Let's collect examples for this here in order to find the API that allows for the cleanest code. 

from pyrpl.py:
`            try:`
                `self.c.pyrpl.loglevel='info'`
            `except KeyError:`
                `self.c["pyrpl"]=dict(loglevel='info')`
