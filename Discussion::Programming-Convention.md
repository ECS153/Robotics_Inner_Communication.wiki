* Language: C++11
* Compiler & Compiling Evroinment for simulator: G++, on Linux / Unix systems
* Compiling Tools: Make
* Testing platform: STM32F4 + FreeRTOS, our last year code
* Naming Convention:
   - Class, struct, attribute, type and enum: Pascal naming, with **C**, **S**, **D**, **T**, **E** as prefix
   - Method and function: Pascal naming
   - local variable: snake or camel casing

### WHY
1. Why last year code: robust, basically minor changes up to now, relative stable (w/ unclear bugs)
1. Why C++11: Keil does support. Our furture dev direction. despite current code arichitecute mainly C, but hybrid √
1. Why C++11+: Safer, easier, more external libraries