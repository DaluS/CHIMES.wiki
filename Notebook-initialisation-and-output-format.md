Output formatting matters for a better exploration. If you are using the in-line version of CHIMES, we recommend to start your code ass follow 


```python 

# IMPROVING THE DISPLAY (OPTIONAL) ##############################
# Better display of tables
import pandas as pd
pd.set_option('display.max_colwidth', None)
pd.set_option("display.colheader_justify","left")

# Interactive tables 
from itables import init_notebook_mode,options
options.columnDefs = [{"className": "dt-left", "targets": "_all"}]
options.classes="display nowrap compact"
options.scrollY="400px"
options.scrollCollapse=True
options.paging=False
init_notebook_mode(all_interactive=True)

# traditional display for ipython
from IPython.display import display,HTML,Markdown
from IPython.display import IFrame

# Better display of plots: latex encoding in plotly
%matplotlib widget
import plotly
plotly.offline.init_notebook_mode()
display(HTML('<script type="text/javascript" async src="https://cdnjs.cloudflare.com/ajax/libs/mathjax/2.7.1/MathJax.js?config=TeX-MML-AM_SVG"></script>'))
```

This cell will typically improve your data frames and matplotlib outputs.

Now, your dataframe output should look like
![image](https://github.com/DaluS/CHIMES/assets/11523050/9692c7fd-c4d7-4f09-8fe6-96f9c048d9b0)
_You can filter using search, order by column ascending and descending order as well as explore multiple pages_