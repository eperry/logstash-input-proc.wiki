#Sample Output 

Parsing the /proc/diskstats  file   here is an example 1 event output. 
```
{
   "dev" : "sda7",
   "writesCompleted" : 614168,
   "sectorsRead" : 4462466,
   "major" : 8,
   "minor" : 7,
   "@version" : "1",
   "raw" : "   8       7 sda7 187955 19719 4462466 2559540 614168 633774 24772320 11065688 0 3155364 13626172\n",
   "ioWeightedTimeSpentMS" : 13626172,
   "ioTimeSpentMS" : 3155364,
   "writesMerged" : 633774,
   "readsTimeSpentMS" : 2559540,
   "host" : "coperdragon",
   "iosInProgress" : 0,
   "readsCompleted" : 187955,
   "writesTimeSpentMS" : 11065688,
   "file" : "/proc/diskstats",
   "sectorsWritten" : 24772320,
   "type" : "diskstats",
   "@timestamp" : "2015-06-21T17:16:16.968Z",
   "readsMerged" : 19719
}
```
