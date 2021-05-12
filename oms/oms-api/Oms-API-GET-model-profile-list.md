Get list of profile names by model name or model digest.

Profile is a set of key-value options, similar to ini-file, which can be used to run the model. Please keep in mind, there is no actual link between profiles and models and any profile can be applied to run any model (it is by design, similar to ini-file).

**Methods:**
```
GET /api/model/:model/profile-list
GET /api/model-profile-list?model=modelNameOrDigest
```

**Arguments:**
```
:model - (required) model digest or model name
```
Model can be identified by digest or by model name. It is recommended to use digest because it is uniquely identifies model. It is possible to use model name, which is more human readable than digest, but if there are multiple models with same name in database than result is undefined.

Model digest or name is used by server to find SQLite database. There is no explicit link between model and profile. All profile name from that database will be selected.

**Call examples:**
```
http://localhost:4040/api/model/modelOne/profile-list
http://localhost:4040/api/model-profile-list?model=modelOne
```

**Return example:**
```
[
  "modelOne"
]
```

