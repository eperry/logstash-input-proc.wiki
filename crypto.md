# Sample Output 

Parsing the /proc/crypto file here is an example event
```
{
   "@timestamp" : "2015-06-21T17:16:17.208Z",
   "crypto" : {
      "priority" : "300",
      "max" : "keysize",
      "driver" : "aes-aesni",
      "refcnt" : "2",
      "async" : "yes",
      "type" : "cipher",
      "name" : "aes",
      "selftest" : "passed",
      "ivsize" : "0",
      "blocksize" : "16",
      "min" : "keysize",
      "geniv" : "<default>",
      "maxauthsize" : "0",
      "digestsize" : "16",
      "module" : "aesni_intel"
   },
   "type" : "crypto",
   "@version" : "1",
   "host" : "coperdragon",
   "file" : "/proc/crypto"
}
```
