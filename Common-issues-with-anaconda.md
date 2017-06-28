## Problem: The `conda` command does not work
Solution: The default installation of Anaconda in Windows does not add the conda to the PATH environment variable. Therefore, the windows terminal does not find the program by default. To make it work: 
- Execute the Anaconda navigator, click on the left on "Environments", left-click on the arrow next to "root" in the list of environments, and click on "Open Terminal". In the terminal that opens, the conda command should now work such that you can install the PyRPL dependencies. 
- Another solution is to execute the following command in your terminal to activate the conda environment:

    C:\Users\YOUR_USERNAME\Anaconda3\Scripts\activate

Of course, you should insert your own username, and possibly replace the initial part of the command with the actual conda installation directory on your computer.