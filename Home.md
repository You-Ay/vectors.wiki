# The "vectors" Wiki

This Wiki will show you code snippets illustrating the use of the various functionality implemented in this project. A good way to get started as a collaborator is to try these code snippets in your `main.c` and adapt them, for example to solve some math homework.

## Compiling

1. Download all files into a single directory. 
2. **If you use the GCC compiler**, open the directory in a terminal (CMD or PowerShell in Windows).
3. A simple `gcc *.c -O3 -fopenmp -lm` will create an executable, in Windows, `gcc (.*\.c )*(.*\.c)` creates the executable a.exe.
4. Launch this file from the terminal to get the output.
5. Explanation: The compiler option `-lm` links the C math library (corresponding to the header `<math.h>`) where standard math functions like `sqrt` are defined, `-fopenmp` allows parallelization (usage of all available CPUs), `-O3` adds compiler optimizations for a significant performance increase.

### Note
**If you run Windows, it can be practical to use an IDE** (instead of the steps 2-5 above), such as "Eclipse" and "Dev-C++" (but there are lots of other possibities, see also: https://en.wikipedia.org/wiki/Comparison_of_integrated_development_environments#C/C++ )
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

## Create and print rays, planes, and spheres (`objects.h` and `objects.c`)

### Rays

Rays are represented parametrically and are defined by one point on the ray and a directional vector. Creating an exemplary ray works like this:

```C
point P = vector_assign(1, 1, 2); // point on the ray
vector v = vector_assign(0, 3, -1); // ray direction

ray g = ray_assign(P, v);
```

Calling `ray_print(g, 0)` returns the string `"x = (1, 1, 2) + r (0, 3, -1)"` describing the ray's parametric representation with a real parameter `r`. As always, the second argument in the print routine specifies the number of digits after the decimal point.

### Planes and their representations

Planes may be represented in parametric, normal, and cartesian form. Once a plane is created in one of the forms or from three points, the vectors program automatically creates all other representations as well. You may thus assign a plane like this from three given points located on the plane,

```C
point A = vector_assign(1, 0, 0);
point B = vector_assign(0, 1, 0);
point C = vector_assign(0, 0, 1);

plane E = plane_assign_points(A, B, C);
```

or you might create the same plane, say, in normal form:

```C
point P = vector_assign(1, 0, 0); // point on the plane
vector n = vector_assign(1, 1, 1); // normal vector to the plane

plane E = plane_assign_normal(P, n);
```

In any case, you can then print the plane in any other representation, e.g. in cartesian form,

```C
printf("E : %s\n", plane_print_cartesian(E, 0));
```

yielding `E : 1 x + 1 y + 1 z = 1`.

The functions you may use for assigning and printing planes are declared in `objects.h` and read:

```C
plane plane_assign_parametric(point origin, vector direction_1, vector direction_2);
plane plane_assign_normal(point origin, vector normal);
plane plane_assign_cartesian(double a, double b, double c, double d);
plane plane_assign_points(point A, point B, point C);

char * plane_print_parametric(plane E, int places);
char * plane_print_normal(plane E, int places);
char * plane_print_cartesian(plane E, int places);
``` 

### Spheres

Spheres are defined by their center and their radius, e.g.,

```C
point C = vector_assign(1, 2, 1);
double r = 2.0;

sphere S = sphere_assign(C, r);
```

and printing the equation of the sphere is done by calling `sphere_print(S, 0)` returning the string `"S : (x-1)^2 + (y-2)^2 + (z-1)^2 = 2^2"`.

## Calculating intersections

Currently, the vectors program only determines relative positions and intersections of type ray/ray, ray/plane, and ray/sphere. The latter two are required for ray tracing. After having created some objects, say,

```C
// ray g
vector u_g = vector_assign(1, 0, 0);
vector v_g = vector_assign(1, 1, 0);
ray g = ray_assign(u_g, v_g);

// ray h
vector u_h = vector_assign(0, 0, 0);
vector v_h = vector_assign(1, 1, 1);
ray h = ray_assign(u_h, v_h);

// plane E
point A = vector_assign(1, 0, 0);
point B = vector_assign(0, 1, 0);
point C = vector_assign(0, 0, 1);
plane E = plane_assign_points(A, B, C);

// sphere S
point M = vector_assign(2, 0, 0);
double R = 1;
sphere S = sphere_assign(M, R);
```

the relative positions and intersections are obtained by calling the corresponding `intersect_*` routine:

```C
intersection intersect_ray_ray(const ray *g, const ray *h);
intersection intersect_ray_plane(const ray *g, const plane *E);
intersection intersect_ray_sphere(const ray *g, const sphere *S);
```

Here, the `intersection` data structure stores all intersection details, like the kind of the relative position (parallel / skew / intersecting / ...) as well as the intersection point and the parameter value of the ray g at the intersection. In our example, we may call

```C
// intersections
intersection I_gh = intersect_ray_ray(&g, &h);
intersection I_gE = intersect_ray_plane(&g, &E);
intersection I_gS = intersect_ray_sphere(&g, &S);
```

Note that the `intersect_*` routines expect pointers as arguments, why we have to add the `&` operator to pass the object's address. Reading out the intersection details is easiest with the corresponding `intersection_print_*` facility, passing the pointer to the intersection structure and the number of decimal places after the decimal point:

```C
// print to screen
intersection_print_ray_ray(&I_gh, 1);
intersection_print_ray_plane(&I_gE, 1);
intersection_print_ray_sphere(&I_gS, 1);
```

This yields a practical print to screen:

```
Skew, no intersection
Intersection at (1.0, 0.0, 0.0), ray parameter r = 0.000000
Two intersections at (1.0, 0.0, 0.0) and (2.0, 1.0, 0.0), ray parameters r = 0.000000, r_2 = 1.000000
```

## Visualizing objects

0. For visualizing objects, make sure you have installed one of the two following free and cross platform graphing utilites:
* [GeoGebra](https://www.geogebra.org), which is a practical and quite powerful tool for vector calculus and visualization.
* [Gnuplot](http://www.gnuplot.info/). In Linux, you will find it in your favourite package manager. For example, `sudo apt-get install gnuplot` will do the job in Debian-based distros.

1. Suppose that you have created, in your "vectors" program, some objects that you would like to visualize:
```C
// some vectors

vector v = vector_assign(1.0, 2.0, 0.0);
vector w = vector_assign(-3.0, 1.0, 1.5);

// some ray
	
vector u_g = vector_assign(1, 0, 0);
vector v_g = vector_assign(1, 1, 0);
ray g = ray_assign(u_g, v_g);
	
// some plane 
	
vector a_E = vector_assign(0, 0, -1);
vector u_E = vector_assign(1, 0, 0);
vector v_E = vector_assign(0, 1, 0);
plane E = plane_assign_parametric(a_E, u_E, v_E);

// some spheres

vector c_1 = vector_assign(0, 0, 0);
double r_1 = 2;
sphere S_1 = sphere_assign(c_1, r_1);

vector c_2 = vector_assign(0, 0, 3);
double r_2 = 1;
sphere S_2 = sphere_assign(c_2, r_2);
```

2. Once the objects are there, we store them in a single `collection` data structure. We call the function `collection_assign` with a string specifying the objects we are passing, and then with just all the objects (in the order: vectors, rays, planes, spheres). The string "vvrpss" stands for "vector vector ray plane sphere sphere" and just specifies which objects we are passing. At the end of the program, we free the memory allocated for the `collection` instance.
```C
collection *bunch = collection_assign("vvrpss", v, w, g, E, S_1, S_2);

// ...

collection_free(bunch); // free memory after usage
```

3. The collection is now ready for print. You may use one of the following functions:
```C
print_geogebra("geogebra.txt", bunch);
print_gnuplot("gnuplot.txt", bunch, -6, 6, -6, 6, -2, 4);
```
* The plain text file `geogebra.txt` in this example will contain a GeoGebra command that you can directly copy and paste into the GeoGebra 3D input line.
* The file `gnuplot.txt` will store all plotting commands that we will later load into Gnuplot. The various numbers define the ranges of the x, y, and z axes. Here, x goes from -6 to 6, as does y, z goes from -2 to 4. To get a realistic scaling, it's generally good to assign half the range for z as for the other coordinates. In the interactive Gnuplot input line, type: `gnuplot> load 'gnuplot.txt'`

4. The output should look like this for GeoGebra and for Gnuplot respectively:
![GeoGebra example](https://github.com/You-Ay/vectors/blob/master/images/geogebra-example.png)
![Gnuplot example](https://github.com/You-Ay/vectors/blob/master/images/gnuplot-example.png)

# How a ray tracer works (our objective)

Ray tracing is a rendering technique.
The aim of ray tracing is to visualize objects (in our case: planes and spheres) in a realistic way by simulating the effects of the virtual objects texture on the light rays. 

## In reality
Basically, all light sources emit rays of light (traveling photons), which will (or not) intersect with the surface of an object. 
There are _four main interactions_ between rays of light and objects: 

**- Absorption :** The photons are taken up by the matter. When an object is dark compared to others, that means it absorbs the light more.

**- Reflection :** The rays intersects in a certain angle with the perpendicular and then reflects of 
with the same geometrical angle.

**- Scattering:** Some rays can also be deviated - depending on the material - into any other directions, which is also called diffuse reflection.

**- Refraction:** When the light is passing from one medium to another (for example glass/water to air)
the light can be deviated from its initial direction.

When we place a camera in the environment, the lense will intercept some rays and focus them onto the camera chip (for digital cameras). This creates a similar image to what we can perceive through our eyes. 

## In a ray tracing program
To optimize the rendering process, as the only rays that are interesting for us are the rays that are intercepted by the camera, a ray tracing program does the same the other way round:

Instead of intercepting rays, the camera shoots rays. Actually, instead of a camera, a 2D image space in front of the object space is used. Each pixel of the image spaces creates a ray which travels to the object scene. The program calculates which rays intersect with a surface and where the intersection points are. Then, the ray processes the rays and creates the new rays which result from the interactions between ray and surface. 
This permits to sample the lighting conditions of the scene so that precise lighting and shading 
in the objects space can be computed. The lighting especially depends on the light source(s).
The more rays are created and processed, the better the resolution of the final image will be. 

That is why setting a computer game to the highest resolution can lead to slowness if the computer isn't performant enough: If the game renders through ray tracing, which is often the case, a higher resolution means that more rays have to be processed, however, if the computer isn't able to do so, it will be obliged to render less images per second to be able to still render in the chosen resolution.