```json
{
  "name": "my-app",
  "description": "My application",
  "short_description": "My application",
  "owners": ["user1", "snake"],
  "authors": [
    "Some. O <someone@m.m>",
    "Another. O (Yes) <anothero@anom.m>"
  ],
  "license": "GPL-3",
  "tags": ["aaa", "bbb", "xxx"],
  "versions": {
    "0.0.1": {
      "files": {
         "http://example.com/file1": {
           "path": "/lib/filename1"
         },
         "http://example.com/file2": {
           "path": "/bin/filename2"
         },
         "http://example.com/file3": {
           "path": "/lib/super-program-data/filename3"
        }
      },
      "depends": {
         "some-package": {
           "version": "*",
           "type": "required"
         },
         "some-package-docs": {
           "version": "1.0",
           "type": "optional"
        }
      },
      "changes": "Changes..."
    }
  },
  "screenshots": {
    "http://example.com/img1.png": "description",
    "http://example.com/img2.png": "description",
    "http://example.com/img3.png": "description"
  },
  "stats": {
    "views": 0,
    "date": {
      "created": "2016-10-01 12:34:56",
      "last-update": "2016-10-05 16:23:30"
    }
  }
}
```

<table>
<tr>
<th>Model</th>
<th>Description</th>
</tr>
<tr>
<td>
<pre>
{"name": "",
</pre>
</td>
<td>
The name of package. May only contain alphanumerical characters, and dash.
</td>
</tr>
<tr>
<td>
<pre>
 "description": "",
</pre>
</td>
<td>
The full description of the package, formatted as a Markdown document.
</td>
</tr>
<tr>
<td>
<pre>
 "short_description": "",
</pre>
</td>
<td>
The short description of the package, as plain-text. It must be no more than 140 characters.
</td>
</tr>
<tr>
<td>
<pre>
 "owners": [
   "username",
   "username"
 ],
</pre>
</td>
<td>
The owners of the package. They can edit and delete the package.
</td>
</tr>
<tr>
<td>
<pre>
 "authors": [
   "Name <email@provider.com>",
   "Name <email@provider.com>"
 ],
</pre>
</td>
<td>
The program authors.
</td>
</tr>
<tr>
<td>
<pre>
 "license": "Apache 2.0",
</pre>
</td>
<td>
The program license.
</td>
</tr>
<tr>
<td>
<pre>
 "tags": [
   "tag 1",
   "tag 2"
 ],
</pre>
</td>
<td>
The list of package tags.
</td>
</tr>
<tr>
<td>
<pre>
 "versions": {
</pre>
</td>
<td>
The package versions.
</td>
</tr>
<tr>
<td>
<pre>
   "1.0.0": {
</pre>
</td>
<td>
A version of the package. The <a href="http://semver.org">Semantic Versioning</a> must be used.
</td>
</tr>
<tr>
<td>
<pre>
     "files": {
</pre>
</td>
<td>
The list of version files.
</td>
</tr>
<tr>
<td>
<pre>
       "http://example.com/file-1": {
</pre>
</td>
<td>
The URL to file.
</td>
</tr>
<tr>
<td>
<pre>
         "dir": "/usr/bin",
</pre>
</td>
<td>
The <i>directory</i> where the file will be downloaded.

<b>Deprecated, will be removed in hel@4.0.0.</b> Use <code>path</code> instead.
</td>
</tr>
<tr>
<td>
<pre>
         "name": "file.lua",
</pre>
</td>
<td>
The name of the file. Must not end in slash.

<b>Deprecated, will be removed in hel@4.0.0.</b> Use <code>path</code> instead.
</td>
</tr>
<tr>
<td>
<pre>
         "path": "/dir/file.lua"
       }
     },
</pre>
</td>
<td>
The path to file from the root directory. Must not end in slash.
<tr>
<td>
<pre>
    "depends": {
</pre>
</td>
<td>
The list of program dependencies.
</td>
</tr>
<tr>
<td>
<pre>
       "dep-package": {
</pre>
</td>
<td>
The name of the dependency package.
</td>
</tr>
<tr>
<td>
<pre>
         "type": "recommended",
</pre>
</td>
<td>
The type of the dependency. Either <code>recommended</code>, <code>optional</code>, or <code>required</code>.
</td>
</tr>
<tr>
<td>
<pre>
         "version": "~2.0"
       }
     }
</pre>
</td>
<td>
Version constraint.
</td>
</tr>
<tr>
<td>
<pre>
   "changes": ""
 },
</pre>
</td>
<td>
The changelog, formatted as a Markdown document.
</td>
</tr>
<tr>
<td>
<pre>
 "screenshots": {
</pre>
</td>
<td>
The list of screenshots (or package-related images in general)
</td>
</tr>
<tr>
<td>
<pre>
   "http://example.com/img.png": ""
 },
</pre>
</td>
<td>
<table>
<tr>
<td>
The URL to image.
</td>
<td>
<b>
:
</b>
</td>
<td>
The description of the image.
</td>
</tr>
</table>
</td>
</tr>
<tr>
<td>
<pre>
 "stats": {
</pre>
</td>
<td>
The package statistics.
</td>
</tr>
<tr>
<td>
<pre>
   "views": 10,
</pre>
</td>
<td>
How many times the package has been accessed.
</td>
</tr>
<tr>
<td>
<pre>
   "date": {
     "created": "2016-01-01 12:34:56",
</pre>
</td>
<td>
When the package has been created (UTC).
</td>
</tr>
<tr>
<td>
<pre>
     "last-update": "2016-06-01 12:34:56"
   }
 }
}
</pre>
</td>
<td>
The last time the package has been updated (UTC).
</td>
</tr>
</table>


# Changes
Version | Changes
-------:|:-----------------------------------------
`3.3.0` | Deprecated `dir` and `name`, added `path`.
`3.0.0` | Removed `stats.downloads`.

# See Also
* [`/packages` route](https://github.com/hel-repo/hel/wiki/Packages-route)
* [`/packages/:name` route](https://github.com/hel-repo/hel/wiki/Package-route)