C++ can emulate dynamic behavior in the same way that C# emulates dynamic behavior; they both (with extension) use a layer enabling the runtime evaluation of type information that was unknown at compile time.  The syntax of both the C++ and C# languages are different; C++ syntax _is different_ than the C# syntax, but C# syntax is also different than any other "dynamic" language syntax.  In turn, don't expect the same semantics in all languages to invoke this dynamic behavior..  Preprocessing and compiling dynamic C# into an IL disassembly project will probably give hints as to what I am trying to explain here.  The proof is in the concept below (which is feasible with my current progress):

C++
```c++
dynamic ukn = { 
   (unknown) method_info ("print_what", [] (dynamic  _this, dynamic* params) {
        Console::WriteLine(_this["mWhat"].field());
   },
   (unknown) field_info ("mWhat", "Hello World");
};

ukn["mWhat"].field((100);
ukn["print_what"].method(null);
ukn["mWhat"].field()ukn["mWhat"].field_type()->FullName());
ukn["print_what"].method(null);

// output: 
// 100
// uint
```
C#
```c#
dynamic ukn = new ExpandoObject();
ukn.print_what = (Action)(() => System.Console.WriteLine(ukn.mWhat));
ukn.mWhat = "Hello world";

ukn.mWhat = 100;
ukn.print_what();
ukn.mWhat = ukn.mWhat.GetType();
ukn.print_what(); 

// output:
// 100
// System.Int32
```
C# is cleaner looking, less sloppy and less error prone, but you probably make more errors using IL and C++ is similar to the IL that C# is compiled into before becoming machine code.  Because C++ has a flexible legacy syntax for low-level preprocessing, the language semantics can be extended so you can also achieve a touch of syntactic sugar...

```c++
dynamic ukn = {
  method_begin(print_what, { 
     Console::WriteLine(_this.field(mWhat)); 
  } method_end,
  field_info(mWhat, "Hello World")
};

ukn.field(mWhat) = 100;
ukn.method(print_what)(null);
ukn.field(mWhat) = ukn.typeof(mWhat)->FullName();
ukn.method(print_what)(null);
```

...and have the same dynamic effect observed in other dynamic languages.  This type of dyanmic effect allows for C++ templates to be compiled as reflected type information, and is actually a result from that implementation. 
