# Using complex data types

## Supported data types

The list of data types that can be used in ngrest services as requests and responses are:

1. Basic types: bool, integer types, float types;
2. Enumerated types: `enum` and `enum class`. Nested `enums` with `struct` parent are supported too;
3. STL string: `std::string`;
4. C++ Structures. Nested structures and inherited structures are supported too;
5. STL array containers: `std::vector`, `std::list` holding supported data types (1-7);
6. STL map containers: `std::map`, `std::unordeder_map` holding data types 1-3 as a key and data types 1-7 as value;
7. Typedefs to data types above;

Additional ngrest types supported in requests:

1. `ngrest::Callback<T>` - asynchronous callback type;
2. `ngrest::MessageContext` - message context with partially processed data. Used to get full control on message processing or to perform reply with custom content type.

## Unsupported data types

ngrest does not support to serialize:

1. Pointers;
2. References;
3. Templates;
4. Classes -- they're completely ignored;
5. Private and protected fields of structures;
6. Private and protected structure inheritance;
7. Any other things not defined as supported.

## Examples of mapping the C++ data types to JSON:

Here are few structures for using in example:

```C++
struct Person {
    enum class JobType {
        Unknown,
        Employee,
        Homemaker
    };

    int id;
    std::string name;
    std::string email;
    bool emailConfirmed;
    int age;
    JobType jobType;
    float rating;
};

struct Simple {
    int id;
    std::string name;
};

struct Parent: public Simple {
    struct Nested {
        int someData;
    };

    Nested nested;
};

struct Child: public Parent {
    int type;
};

```

Here are examples on how C++ data types are serialized:

<table>
  <thead>
    <tr>
      <td><b>C++ value</b></td>
      <td><b>JSON</b></td>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
<pre>
Person p = {
  12, // id
  "John Smith", // name
  "johnsmith@example.org", // email
  true, // email confirmed
  21, // age
  JobType::Employee, // job type
  1.0f // rating
};
</pre>
      </td>

      <td>
<pre>
{
  "id": 12,
  "name": "John Smith",
  "email": "johnsmith@example.org",
  "emailConfirmed": true,
  "age": 21, // age
  "jobType": "Employee",
  "rating": 1.0
};
</pre>
      </td>
    </tr>

    <tr>
      <td>
<pre>
Child c = {
    5, // id
    "Thing", // name
    { // nested 
        145 // someData
    }
};
</pre>
      </td>

      <td>
<pre>
{
    "id": 5,
    "name": "Thing",
    {
        "someData": 145
    }
}
</pre>
      </td>
    </tr>

    <tr>
      <td>
<pre>
std::list&lt;int&gt; l = {5, 4, 3, 2, 1};
</pre>
      </td>

      <td>
<pre>
[5, 4, 3, 2, 1]
</pre>
      </td>
    </tr>

    <tr>
      <td>
<pre>
std::list&lt;Simple&gt; l = {{1, "One"}, {2, "Two"}};
</pre>
      </td>

      <td>
<pre>
[
  {"id": 1, "name": "One"},
  {"id": 2, "name": "Two"}
]
</pre>
      </td>
    </tr>


    <tr>
      <td>
<pre>
std::map&lt;int, std::string&gt; m = {
    {1, "One"},
    {2, "Two"}
};
</pre>
      </td>

      <td>
<pre>
{
  "1": "One",
  "2": "Two"
}
</pre>
      </td>
    </tr>


    <tr>
      <td>
<pre>
std::map&lt;std::string, Simple&gt; m = {
    {"one", {1, "One"}},
    {"two", {2, "Two"}}
};
</pre>
      </td>

      <td>
<pre>
{
  "one": {"id": 1, "name": "One"},
  "two": {"id": 2, "name": "Two"}
}
</pre>
      </td>
    </tr>

  </tdody>
</table>

See also [[Example of ngrest service with using the complex types|Example-of-ngrest-service-with-using-the-complex-types]]