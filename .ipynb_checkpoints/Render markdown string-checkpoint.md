**<span style="color:purple">npdoc&#95;to&#95;md.render&#95;md&#95;string</span>_(text)_**


Renders a markdown string containing (or not) placeholders - see **docstring of
npdoc_to_md.render_placeholder_string** !! - to automatically fetch and convert
Python docstrings to pretty markdown.


#### Parameters
* text : <b><i>str</i></b>  Markdown string

#### Examples
```python
import pandas
from npdoc_to_md import render_md_string

md = \"""pandas is a very cool library!\n\n # Docstring of pd.Series.to_list\n\n{{"obj":"pandas.Series.to_list",
     "alias":"pd.Series.to_list", "ex_md_flavor":"markdown"}}\""" # doctest: +SKIP
md_rendered = render_md_string(md) # doctest: +SKIP
print(md_rendered) # doctest: +SKIP
```
```python
pandas is a very cool library!
```

# Docstring of pd.Series.to_list

**<span style="color:purple">pd.Series.to&#95;list</span>_()_**

Return a list of the values.

These are each a scalar type, which is a Python scalar
(for str, int, float) or a pandas scalar
(for Timestamp/Timedelta/Interval/Period)

#### Returns
<b><i>list</i></b>

#### See Also
* numpy.ndarray.tolist : Return the array as an a.ndim-levels deep
nested list of Python scalars.