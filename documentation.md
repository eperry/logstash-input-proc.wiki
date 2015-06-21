This plugin is to read the /proc virtual file system , decode the files in it.
I am using the following pages for reference 

- http://man7.org/linux/man-pages/man5/proc.5.html
- 

[Cpuinfo](cpuinfo.md)

[LoadAverage](loadavg.md)

[Mounts](mounts.md)

[Pidstats](pidstats.md)

[Sysipcshm](sysipcshm.md)

[Wireless](wireless.md)

[Crypto](crypto.md)

[DiskStats](diskstats.md)

[Meminfo](meminfo.md)

[netdev](netdev.md)

[VmStats](vmstats.md)




# Logstash Plugin

## To install for use
```
${LS_HOME}/bin/plugin install logstash-input-proc
```

## Example Config all features enabled
```ruby
input {
    proc {
        interval=>60
        vmstats =>{ }
        loadavg =>{ }
        meminfo =>{ }
        pidstats =>{ 
            user => "root"
        }
        
    }
}

output { 
    stdout{ 
        codec=>"rubydebug"
    }
}
```
##Example Minimal

```ruby
input {
    proc {
        interval=>60
        meminfo =>{ }
    }
}

output { 
    stdout{ 
        codec=>"rubydebug"
    }
}
```

