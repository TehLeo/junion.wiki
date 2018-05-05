**Design**

* Ability to define struct types with similar syntax to a class.
* Struct types can not inherit or be inherited from.
* ability to use constructors
* ability to use non-static methods
* struct & field memory alignment
* no runtime type information
* no memory overhead for data storage except for alignment
* optionally allow specifying custom memory layout
* performance similar to primitive types

Example:
```java
@Struct
public class Vec3 {
    public float x;
    public double y;
    public byte z;
}
```
Vec3 has the following data:
```
0    4        12
|   x|       y|z|
```
More information about <a href="https://en.wikipedia.org/wiki/Data_structure_alignment" target="_blank">Data Structure Alignment</a>
In total 13 bytes are required for storage. 












