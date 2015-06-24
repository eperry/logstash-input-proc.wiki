This plugin is to read the /proc virtual file system , decode the files in it.
I am using the following pages for reference http://man7.org/linux/man-pages/man5/proc.5.html
 

[Cpuinfo](cpuinfo)

[LoadAverage](loadavg)

[Mounts](mounts)

[Pidstats](pidstats)

[Sysipcshm](sysipcshm)

[Wireless](wireless)

[Crypto](crypto)

[DiskStats](diskstats)

[Meminfo](meminfo)

[netdev](netdev)

[VmStats](vmstats)




# Logstash Plugin

## To install for use
```
${LS_HOME}/bin/plugin install logstash-input-proc
```

## Example Config features enabled 
(see the logstash.conf in the repo for the most current example settings)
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

