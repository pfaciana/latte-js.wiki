{fetch} is used to retrieve files from the local file system, http, or ftp and display the contents.

The value of the file attribute is passed to [Latte.prototype.getFile()](https://github.com/pfaciana/latte-js/wiki/getFile) method to get contents of included template. It is up to Latte user to override this method and provide file's text. 

<table>
<tbody>
<tr>
<th> Attribute </th>
<th> Required </th>
<th> Default </th>
<th> Description </th>
</tr>
<tr>
<td>file</td>
<td>Yes</td>
<td>n/a</td>
<td>The file, http or ftp site to fetch</td>
</tr>
<tr>
<td>assign</td>
<td>No</td>
<td>n/a</td>
<td>The template variable the output will be assigned to</td>
</tr>
</tbody>
</table>

see also [{fetch} in PHP Smarty documentation](http://www.smarty.net/docs/en/language.function.fetch.tpl)