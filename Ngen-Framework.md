## Ngen Framework ##
I started this framework after my attempts to create a standard kernel API for a pet operating system that I was developing.  I wanted this OS to have an API that with a low learning-curve, and any generated code had be easier to follow than existing system APIs.  I decided that instead of using meaningless, cryptic and confusing acronyms, the framework APIs would use human readable words.  This allows you to understand your code no different than you can understand this sentence.  Without using acronyms in my API, you can focus on teaching the concepts of behind the algorithms rather than the unclear definition of a new word.   

Take the following two _Hello World!_ examples; one using the standard C++ library, and one using the Ngen C++ Framework:

#### Standard C++ ####
```c++
#include <iostream>
#include <string>

using namespace std; // single-access point for API

int main(const char** args, int argc) {
   cout << "Hello world!" << endl;
   cin.get(); // pause until key hit
   return 0;
}
```

#### Ngen C++ ####
```c++
#include <Ngen>

using namespace Ngen; 

int main(const char** args, int argc) {
   Console::WriteLine(E"Hello world");
   Console::ReadKey();
   return 0;
}
```

The differences between each piece of code is obvious, but behind the scenes these two pieces of code do the exact same transformations.  Maybe not the same way, but the resulting state of the application is the same in both examples.  Look at this code as if it were the first time you have ever seen C++ source code.  The standard library hurts the learning curve of C++ by using "meaningless" acronyms to declare its API.  It took me a while to understand the C++ syntax because it was hard to understand the standard library.  Think about the `std` namespace from a first-time developer perspective; nobody wants an `std`, and look at `std::cout`; "What is that?", one might ask.  

With the Ngen Framework, you will be reading your algorithms instead of reading your code.  This will become more clear to you the more you take advantage of this great project.   Along with making the API easy to understand from first glance, I wanted to place restrictions on the C++ language to reduce complexities that arise from the overuse of language features, such as template meta-programming, polymorphism, and multidimensional pointer depths.  Obviously, I cannot change the C++ standard, but I can standardize a set of programming rules to follow when using the Ngen Framework; [NPSC++](https://github.com/zackeryfix/ngen/wiki/Ngen-Programming-Standard).

### Feature Set (See [milestones](https://github.com/zackeryfix/ngen/milestones))###

Currently, the Ngen Framework has many libraries that will be slammed full reusable code features.  The primary goal is to offer a feature-rich API for C++ developers that working on the next-generation of applications.  This includes low-level system drivers, high-performance games, accurate simulations, and even web-services and websites. 

The following outline the components of the framework, the libraries associated with them, and the features they will provide:

TODO
 