This page describes both the `/users` and `/users/:name` routes.

## Get user info
**Requires authorization**. [Has an ACE](https://github.com/hel-repo/hel/wiki/Access-Control).

Send a `GET` request to `/users/:name`.

### Responses

Status          | Comment
:---------------|:-------------
`200 OK`        |
`404 Not Found` | No such user.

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
GET /users/nickname HTTP/1.1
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
 "data": {"nickname": "nickname",
          "groups": ["group1", "group2"]},
 ...
}
</pre>
</td>
</tr>
<tr>
<td valign="top">
<pre>
GET /users/no-such-nickname HTTP/1.1
Cookie: ...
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

## Delete a user
**Requires authorization**.

Send a `DELETE` request to `/users/:name`.

### Responses

Status           | Comment
:----------------|:--------------------------
`201 No Content` | User deleted successfully.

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
DELETE /users/nickname
Cookie: ...
...
</pre>
</td>
<td valign="top">
<pre>
HTTP/1.1 201 No Content
...
</pre>
</td>
</tr>
</table>

## List users
Send a `GET` request to `/users`. The query parameters are:

Name     | Type              | Comment
:--------|:------------------|:-----------------------------------------------------
`offset` | integer, optional | Zero-based offset from the beginning of the list.
`groups` | strings           | User list is filtered by the provided list of groups.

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
GET /users HTTP/1.1
...
</pre>
</td>
<td>
<pre>
HTTP/1.1 200 OK
...

{"success": true,
 "code": 200,
 "data": {
   "offset": 0,
   "total": 150,
   "sent": 20,
   "truncated": true,
   "list": [
     {"nickname": "user-1",
      "groups": [...]},
     ...
   ]
 },
 ...
}
</pre>
</td>
</tr>
<tr>
<td valign="top">
<pre>
GET /users?offset=10&groups=group-1&groups=group2 HTTP/1.1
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
   "offset": 10,
   "sent": 20,
   "total": 150,
   "truncated": true,
   "list": [
     {"nickname": "user-123",
      "groups": ["group-1", "group-2", ...]},
     ...
   ]
 },
 ...
}
</pre>
</td>
</tr>
</table>

# Changes
Version | Changes
-------:|:--------------------------------------------
`3.0.0` | Added metadata to the result of `Users:GET`.