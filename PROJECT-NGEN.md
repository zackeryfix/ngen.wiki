# What is the NGEN project? #
This project is an amazing effort to provide a powerful suite tools and high-level libraries to the C++ programming language that offer a wide range of feature rich components.  

## Ngen Framework ##
I started this framework after my attempts at creating a standard kernel API for a pet operating system that I was developing.  I needed an API that has a low learning curve and would generate code that is natural to read and easier to follow.  Inspired by the .NET framework, I accomplish this by taking advantage of human language to build an immediate personal understanding to symbols used in the public APIs. Instead of using meaningless and confusing acronyms, the framework APIs use human readable words instead of using cryptic acronyms.  Take the following two _Hello World!_ examples; one using the standard C++ library, and one using the Ngen C++ Framework:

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

The differences between each piece of code is obvious, and the point here is to observe this code as if it were the first time you have seen C++ source.  In teaching C++, by using the standard library, you also have to clearly explain all the symbols that you use, where by using the Ngen Framework, you only have to explain the algorithm.  This is because the standard library hurts the learning curve of C++ by using "meaningless" acronyms to declare its API.  Think about the `std` namespace from a first-time developer perspective; nobody wants an `std`, and look at `std::cout`; what is that?

With the Ngen Framework, you will be reading your algorithms instead of reading your code.  This will become more clear to you the more you take advantage of this great project.
 