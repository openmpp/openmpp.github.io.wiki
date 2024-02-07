GET web-service state.

This method return disk use state: summary of disk use and list of model database files size.

*This is a beta version and may change in the future.*

**Method:**
```
GET /api/service/disk-use
```

**Call examples:**
```
http://localhost:4040/api/service/disk-use
```

**Example:**
```
{
  "IsDiskUse": true,
  "DiskUseState": {
    "IsOver": false,
    "ScanInterval": 11000,
    "Limit": 12884901888,
    "AllLimit": 85899345920,
    "AllSize": 11401120043,
    "TotalSize": 11401120043,
    "BinSize": 11363374338,
    "DbSize": 11277418496,
    "DownSize": 13977232,
    "UpSize": 23768473,
    "UpdateTs": 1707275824187
  },
  "DbDiskUse": [{
      "Digest": "4114671ac687e8164f43e6f90ec14d65",
      "Size": 11150643200,
      "ModTs": 1701845412131
    }, {
      "Digest": "d90e1e9a49a06d972ecf1d50e684c62b",
      "Size": 872448,
      "ModTs": 1707196254975
    }, {
      "Digest": "_201208171604590148_",
      "Size": 125902848,
      "ModTs": 1707143875935
    }
  ]
}
```
