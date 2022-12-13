These functions are included with Aquard as they can help make a few things easier


# Count function
this function counts how many something is in something.
We can ask ourselves how many characters(including spaces) are in string 'Hello, World!'
in Aquard we will do it like that
```
fn main() {

   println(int(count(char,str(Hello, World))));

}
```

but if we want count how many characters there are without dots,commas,question marks, and exclamation marks?
don't worry it's simple
```
fn main() {
   uno = int(count(char,str(Hello world)));
   due = int(count(char( ),str(Hello world))+count(char(.),str(Hello world))+count(char(,),str(Hello world))+count(char(?),str(Hello world)))
   println(str(str(There are ),int(uno-due)),str( letters in phrase Hello world))
   
}
```
Too long?
```
fn main() {
   uno = int(count(char,str(Hello world)));
   due = list(char(.),char(,),char(!),char( ))
   tre = int(count(due,str(Hello world)))
   println(str(str(There are ),int(uno-tre)),str( letters in phrase Hello world))
   
}
```
