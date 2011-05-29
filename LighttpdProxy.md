How to run Etherpad Lite behind an proxy:

```lighttpd
$HTTP["host"] =~ "^example.com$" {
  proxy.balance = "hash"
  proxy.server  = ( "" => ( (
                              "host" => "127.0.0.1",
                              "port" => 9001
                            ) )
                  )
}
```

Additional information:
http://redmine.lighttpd.net/wiki/lighttpd/Docs:ModProxy