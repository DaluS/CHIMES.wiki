# Installation 

CHIMES is not on pip (yet)!

To install it:
```
!git clone https://github.com/DaluS/CHIMES
!pip install -r Climath-CHIMES/requirements.txt
```

Then, manually add it to the path if it is not found. 

```
import sys
path = "CHIMES"  # You can change this to your local installation folder, relative or absolute path
sys.path.insert(0,  path)
import chimes as chm
```

We recommend 
* an IDE that works great with `.ipynb` format (IPythonNotebook) for interactive use. For example [visual studio](https://code.visualstudio.com/docs/python/python-tutorial)