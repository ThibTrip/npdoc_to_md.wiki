**<span style="color:purple">npdoc&#95;to&#95;md.render&#95;md&#95;from&#95;obj&#95;docstring</span>_(obj, obj_namespace, examples_md_flavor='python', remove_doctest_blanklines=True)_**


Converts the docstring of an object (e.g. function, class, method)
to a pretty markdown string.


**IMPORTANT**

1. The docstring must be a valid pandas/numpy style docstring! See the following resources:
   * https://pandas.pydata.org/pandas-docs/stable/development/contributing_docstring.html#docstring
   * https://numpydoc.readthedocs.io/en/latest/format.html
2. Before any example in the docstring you can define the markdown flavor/language for its
   output like this: {{LANGUAGE}} e.g. {{markdown}}, {{python}} or {{raw}} for no language
   which creates a raw markdown code block.
   When you do this, this overrides the parameter examples_md_flavor (see Parameters).

#### Parameters
* obj : <b><i>class, function, method</i></b> 
* obj_namespace : <b><i>str</i></b>  Function namespace that should be used for the markdown.
	You can also use your own aliases. For instance
	pd.DataFrame instead of pandas.DataFrame.
* examples_md_flavor : <b><i>str</i></b>  In which language/flavor to render example outputs.
	See https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#code-and-syntax-highlighting
	By default example outputs are encapsulated by \```python\```
	to create a markdown Python code block. You can use any flavor
	you please or the special flag "raw" which will be a code block
	without flavor. If you choose "markdown" there is no encapsulation.
* remove_doctest_blanklines : <b><i>bool, default True</i></b>  If True, replaces "<BLANKLINE>" used for doctest with an empty string.
	See https://docs.python.org/3.8/library/doctest.html#how-are-docstring-examples-recognized

#### Notes
The parameter obj_namespace (e.g. pandas.DataFrame) would be optional
if I was able to retrieve it automatically from the parameter obj but
I am not sure this is always possible.

#### Examples
```python
from pandas import Series
from npdoc_to_md import render_md_from_obj_docstring

md = render_md_from_obj_docstring(obj=Series, obj_namespace="pd.Series")
```