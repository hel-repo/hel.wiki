I should admit, this is the dumbiest route in the app. Nonetheless, this page destribes the route.

Send a `GET` request to `/profile`.

### Responses

Status   | Comment
:--------|:-------
`200 OK` |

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
GET /profile HTTP/1.1
Cookie: ...
...
</pre>
</td>
<td valign="top">
<pre>
HTTP/1.1 200 OK
...

{"success": true,
 "code": 200,
 "data": {"nickname": "..."},
 ...
}
</pre>
</td>
</tr>
<tr>
<td valign="top">
<pre>
GET /profile HTTP/1.1
...
</pre>
</td>
<td valign="top">
<pre>
HTTP/1.1 200 OK
...

{"success": true,
 "code": 200,
 "data": {},
 ...
}
</pre>
</td>
</tr>
</table>


# Changes
Version | Changes
-------:|:----------------------------------------
`3.0.0` | Move field `logged_in` out of the route.

# See Also
* [Authorization](https://github.com/hel-repo/hel/wiki/Auth)