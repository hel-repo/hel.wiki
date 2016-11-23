## Retrieve a package
Send a `GET` request to `/package/:name`.

### Responses

Status          | Comment
:---------------|:-------
`200 OK`        |
`404 Not Found` |

<table>
<tr>
<th>
Request
</th>
<th>
Response
</th>
</tr>
<tr>
<td valign="top">
<pre>
GET /packages/abc HTTP/1.1
...
</pre>
</td>
<td valign="top">
<pre>
HTTP/1.1 200 OK
...

{"success": true,
 "code": 200,
 "data": {
   "name": "abc",
   "description": "...",
   ...
 }
}
</pre>
</td>
</tr>
<tr>
<td valign="top">
<pre>
GET /package/no-such-package HTTP/1.1
...
</pre>
</td>
<td valign="top">
<pre>
HTTP/1.1 404 Not Found
...

{"success": false,
 "code": 400,
 ...
}
</pre>
</td>
</tr>
</table>

## Delete a package
**Requires authorization**. [Has an ACE](https://github.com/hel-repo/hel/wiki/Access-Control).

Send a `DELETE` request to `/packages/:name`.

### Responses
Status           | Comment
:----------------|:---------------------
`204 No Content` | Deleted successfully.
`404 Not Found`  |

<table>
<tr>
<th>
Request
</th>
<th>
Response
</th>
</tr>
<tr>
<td valign="top">
<pre>
DELETE /packages/package HTTP/1.1
Cookie: ...
...
</pre>
</td>
<td valign="top">
<pre>
HTTP/1.1 204 No Content
...
</pre>
</td>
</tr>
<tr>
<td valign="top">
<pre>
DELETE /packages/no-such-package HTTP/1.1
Cookie: ...
...
</pre>
</td>
<td valign="top">
<pre>
HTTP/1.1 404 Not Found
...
</pre>
</td>
</tr>
</table>

## Update a package
**Requires authorization**. [Has an ACE](https://github.com/hel-repo/hel/wiki/Access-Control)

Send a `PATCH` request to `/packages/:name`. The body should contain the parts of package to update. See the [package model](https://github.com/hel-repo/hel/wiki/Package-model) for details.

Set the value to `null` to remove a version, file, dependency, or screenshot.

Sending unexisting version, file, dependency, or screenshot keys is treated as creating a new version, file, dependency, or screenshot, respectively. Note that when creating a new version, you must provide all version fields (`depends`, `files`, `changes`).

### Responses
Status            | Comment
:-----------------|:-------------------------------------------------------------------
`204 No Content`  | Package successfully updated.
`400 Bad Request` | The data is malformed. See `message` for more details on the error.
`404 Not Found`   |

<table>
<tr>
<th>
Request
</th>
<th>
Response
</th>
</tr>
<tr>
<td valign="top">
<pre>
PATCH /package/package HTTP/1.1
Cookie: ...
...

{"name": "new-package",
 "version": {
   "1.12.0": {
     "files": {...},
     "depends": {...},
     "changes": "...",
   },
   "1.0.0": {
     "files": {
       "...": {
         "dir": "/new/path"
       },
       "...": null
     },
     "depends": {
       "...": null
     }
   },
   "1.11.5": null
 },
 "screenshots": {
   "http://example.com/new-image.png": "...",
   "http://example.com/old-image.png": null
 }
}
</pre>
</td>
<td valign="top">
<pre>
HTTP/1.1 204 No Content
...
</pre>
</td>
</tr>
<tr>
<td valign="top">
<pre>
PATCH /packages/package HTTP/1.1
Cookie: ...

{"name": "."}
</pre>
</td>
<td valign="top">
<pre>
HTTP/1.1 400 Bad Request
...

{"success": false,
 "code": 400,
 ...
}
</pre>
</td>
</tr>
<tr>
<td valign="top">
<pre>
PATCH /packages/no-such-package HTTP/1.1
Cookie: ...
...

{}
</pre>
</td>
<td valign="top">
<pre>
HTTP/1.1 404 Not Found
...
</pre>
</td>
</tr>
</table>


# Changes
Version | Changes
-------:|:-----------------------------------------------------------------------
`3.1.0` | `PATCH` and `DELETE` now check for JSON validity and package existence.
`3.0.3` | Refactored the code of package update route a bit.

# See Also
* [Package model](https://github.com/hel-repo/hel/wiki/Package-model)