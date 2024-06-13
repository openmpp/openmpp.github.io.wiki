GET files tree from user files directory on the server.

If user files access enabled in server configuration then user can upload or download files, create or delete folders in user files directory.

*This is a beta version and may change in the future.*

This method retruns files and folders tree under user files server directory.

**Method:**
```
GET /api/files/file-tree/:path
GET /api/files/file-tree?path=....
GET /api/files/file-tree
```

**Arguments:**
```
:path - (optional) if not empty then return list of the files in specified folder, else entire tree of user files.
```

**Call examples from browser:**
```
http://localhost:4040/api/files/file-tree
http://localhost:4040/api/files/file-tree/download
http://localhost:4040/api/files/file-tree?path=upload%2FmodelOne.set.New
```
Please notice URL query parameters: `?path=upload%2FmodelOne.set.New` which is used to specify `upload/modelOne.set.New` path.

**Return example:**
````
[
  {
    "Path": "upload/modelOne.set.New",
    "IsDir": true,
    "Size": 0,
    "ModTime": 1718249290709
  },
  {
    "Path": "upload/modelOne.set.New/modelOne.set.New",
    "IsDir": true,
    "Size": 0,
    "ModTime": 1718249290709
  },
  {
    "Path": "upload/modelOne.set.New/modelOne.set.New/modelOne.set.New.json",
    "IsDir": false,
    "Size": 267,
    "ModTime": 1718249290709
  },
  {
    "Path": "upload/modelOne.set.New/modelOne.set.New/set.New",
    "IsDir": true,
    "Size": 0,
    "ModTime": 1718249290709
  }
]
````
