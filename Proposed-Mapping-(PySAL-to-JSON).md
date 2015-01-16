The idea here is to store the mapping from PySAL types to JSON types (where possible).  This will help with being able to validate input types within the context of service chaining.


| Python Type                     | JSON Type | Fallback Type |
|---------------------------------|-----------|---------------|
| int                             | number    |               |
| float                           | number    |               |
| np.numeric                      | number    |               |
| string                          | string    |               |
| boolean                         | boolean   |               |
| ndarray (n,1)                   | array     |               |
| ndarray(n,n) or (n,k)           |           | matrix        |
| ndarray (higher dimensionality) |           | ndarray       |
| dict                            | object    |               |
| None                            | null      |               |
| W Object                        |           | W             |