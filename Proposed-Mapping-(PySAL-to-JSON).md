The idea here is to store the mapping from PySAL types to JSON types (where possible).  This will help with being able to validate input types within the context of service chaining.


| Python Type                     | JSON Type | Fallback Type |
|---------------------------------|-----------|---------------|
| int                             | integer   |               |
| float                           | float     |               |
| np.numeric                      | float     |               |
| string                          | string    |               |
| boolean                         | boolean   |               |
| ndarray (n,1)                   | array     |               |
| ndarray(n,n) or (n,k)           |           | matrix        |
| dict                            | object    |               |
| None                            | null      |               |
| W Object                        |           | W             |
|---------------------------------|-----------|---------------|
| ndarray (higher dimensionality) |           | ndarray       |