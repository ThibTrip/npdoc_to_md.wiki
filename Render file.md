**<span style="color:purple">npdoc&#95;to&#95;md.render&#95;md&#95;file</span>_(source, destination=None, allow_same_path=False)_**


Renders a markdown file containing (or not) placeholders - see **docstring of
npdoc_to_md.render_placeholder_string** or npdoc_to_md's GitHub wiki page
"Render from object" - to automatically fetch and convert Python docstrings
to pretty markdown.


#### Parameters
* source : <b><i>str</i></b>  Path to the markdown file
* destination : <b><i>str or None, default None</i></b>  If None returns a rendered markdown string.
	Otherwise creates or overwrites a rendered file.
	destination cannot be equal to source!
* allow_same_path : <b><i>bool, default False</i></b>  If :source: is the same as :destination: and
	allow_same_path is False then an error is raised.
	In any other case the value of this parameter
	does not change the behavior of the function.

#### Raises
<b><i>ValueError</i></b>  If destination is the same as source and allow_same_path is False

#### Examples
```python
from npdoc_to_md import render_md_file

# set source and destination
source = "./README_UNRENDERED.md"
destination = "./README.md"

md = render_md_file(source, destination) # doctest: +SKIP
```