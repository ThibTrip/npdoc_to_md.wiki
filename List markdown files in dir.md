**<span style="color:purple">npdoc_to_md.get_markdown_files_in_dir</span>_(dir_path: str) -> dict_**


Lists markdown files in a folder.


#### Parameters
* dir_path : <b><i>str</i></b> 

#### Returns
* path_and_names : <b><i>dict, {str:str}</i></b>  E.g. {'/home/user/README.md':'README.md'}

#### Examples
```python
files_and_names = get_markdown_files_in_dir(".") # doctest: +SKIP
```
```python
{'/home/user/README.md':'README.md'}
```