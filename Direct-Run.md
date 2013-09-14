1. Download FireApp sourcecode form github https://github.com/handlino/FireApp/archive/master.zip
1. unzip & enter the app folder
1. run command

osx:

```
java -Dfile.encoding=utf8 -d32 -client -XstartOnFirstThread\
 -Xbootclasspath/a:lib/java/jruby-complete.jar src/main.rb
```

linux or windows:
 
`java -jar lib/java/jruby-complete.jar src/main.rb`
