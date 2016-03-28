Create the service and name it Pets:

```Bash
ngrest create Pets
cd pets
```

Edit generated sources (located in `Pets/src` directory) like this:

**Pets.h**
```C++
#ifndef PETS_H
#define PETS_H

#include <ngrest/common/Service.h>
#include <string>
#include <list>

struct Pet
{
    enum class Species
    {
        canine,
        feline
    };

    Species species;
    std::string name;
    std::string birthday;
};

//! Pets service
/*! Example of using complex data types */
// *location: pets
class Pets: public ngrest::Service
{
public:
    //! gets list of pets
    std::list<Pet> getPets();
};

#endif // PETS_H
```

**Pets.cpp**

```C++

#include "Pets.h"

std::list<Pet> Pets::getPets()
{
    return std::list<Pet>({
        {
            Pet::Species::canine,
            "spot",
            "Jan 1, 2010"
        },
        {
            Pet::Species::feline,
            "puff",
            "July 4, 2014"
        },
    });
}

```

Start ngrest:

```
ngrest
```

The response from this service:

![image](https://cloud.githubusercontent.com/assets/4038431/13913601/6ecbef0a-ef59-11e5-9d8b-13b1aa7a29cb.png)