```
clj -M -m cljs.main --compile demo.core --repl

Execution error (ClassCastException) at cljs.util/mkdirs (util.cljc:141).
class java.net.URL cannot be cast to class java.io.File (java.net.URL and java.io.File are in module java.base of loader 'bootstrap')
```

