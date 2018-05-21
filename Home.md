# The "vectors" Wiki

This Wiki will show you code snippets illustrating the use of the various functionality implemented in this project. A good way to get started as a collaborator is to try these code snippets in your `main.c` and adapt them, for example to solve some math homework.

## Compiling

1. Download all files into a single directory. 
2. **If you use the GCC compiler**, open the directory in a terminal (CMD or PowerShell in Windows).
3. A simple `gcc *.c -lm` will create an executable, in Windows, `gcc (.*\.c )*(.*\.c)` creates the executable a.exe.
4. Launch this file from the terminal to get the output.
5. Explanation: The compiler option `-lm` links the C math library (corresponding to the header `<math.h>`) where standard math functions like `sqrt` are defined.

### Note
**If you run Windows, it can be practical to use an IDE **(instead of the steps 2-5 above), such as "Eclipse" and "Dev-C++" (but there are lots of other possibities, see also: https://en.wikipedia.org/wiki/Comparison_of_integrated_development_environments#C/C++ )
which allow you to compile and run the program through one single environment.
However, if you choose to use a C/C++ compatible IDE, just make sure in the settings that the IDE doesn't consider the vectors program as a C++ code.




## Create, print and operate on vectors (`vector.h` and `vector.c`)

### Creating vectors

* Creating new objects (vectors, rays, planes, ...) should always be done by the corresponding `assign` function. For vectors, this is `vector vector_assign(double x, double y, double z)` declared in `vector.h`.
* To create a vector v(1, 0, 0), just type:
```c
vector v = vector_assign(1, 0, 0);
```

### Printing vectors

* Likewise, for printing objects to terminal, use the corresponding `print` function, here `char * vector_print(vector v, int places)`. It returns a string (char array), that you can then pass to the standard library `printf` function in order to write it to terminal. 
```c
printf("v = %s\n", vector_print(v, 0));
```
* Here, the specifier `%s` tells the `printf` function that the printed object is a string. The newline character `\n` causes a line break. The `0` tells the `vector_print` function to not show any decimal places after the dot. The output will thus look like: `v = (1, 0, 0)`. If we had written `vector_print(v, 2)`, we would have got `v = (1.00, 0.00, 0.00)`.

### Operating on vectors

* The **length** of a vector is calculated by the `double norm(vector v)` function. For example:
```c
vector v = vector_assign(2, 1, 0);
double length = norm(v);
printf("||v|| = %f\n", length);
```
* This will output the length of the vector v, i.e. a decimal approximation of the square root of 5. Note that the specifier `%f` stands for a floating point number, here `double length`.
* In order to **normalize** v, i.e. to keep its direction but change its length to unity, use the `vector normalize(vector v)` routine:
```c
v = normalize(v); // create a normalized vector and overwrite v
printf("Normalized v: %s\n", vector_print(v, 3));
```
* In our vector space, we may **multiply** or **divide by scalars**, using the `vector multiply(vector v, double a)` and `vector divide(vector v, double a)` functions:
```c
vector u = vector_assign(2, 0, 2);
double a = 2;
vector v = multiply(u, a); // will be (4, 0, 4)
vector w = divide(u, a); // will be (1, 0, 1)
```
* Standard operations on two vectors are **vector addition** and **subtraction**, the **dot** (or **inner**) and the **cross** (or **outer**) product, implemented as `add`, `subtract`, `dot`, and `cross`:
```c
vector u = vector_assign(1, 0, -1);
vector v = vector_assign(1, 1, 2);

vector sum = add(u, v);
vector difference = subtract(u, v);
double inner_product = dot(u, v);
vector outer_product = cross(u, v);

printf("Sum:           %s\n", vector_print(sum, 0));
printf("Difference:    %s\n", vector_print(difference, 0));
printf("Dot product:   %f\n", inner_product);
printf("Cross product: %s\n", vector_print(outer_product, 0));
```