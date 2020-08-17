# Using Dynamic Service Dependencies
Within Declarative Services, by default, services implementations have their service dependencies injected via constructor injection. This is useful when the set of service dependencies are known ahead of time and are unlikely to change during run-time.

There is another method to inject service dependencies into a service object that offers more flexibility to the service author at run-time; the Dynamic Reference Policy.



## Static Reference Policy vs. Dynamic Reference Policy
The static reference policy uses constructor injection to provide service dependencies. This means that the service object is destroyed and created again if the service dependencies need to change (i.e. rebind).

The dynamic policy never uses constructor injection, it uses user defined bind and unbind callback methods to provide the service dependencies to the service object. The callback author is responsible for storing and maintaining the provided service dependencies within the service object.

## Reference Policy Option
Once the type of reference policy has been chosen, the next decision is to choose how frequently rebinding service dependencies will happen. There are two options:

_**Reluctant**_ - seeks to minimize rebinding and reactivation. This is the default.

_**Greedy**_ - seeks to maximize the use of the _best_* service by reactivating and rebinding to the highest ranked service available.


[*]  best is defined as the first registered, highest ranked service available at any given time.

## Rules for rebinding
These are the rules for rebinding when a new or higher ranked service is registered. **Remember, the first registered, highest ranked service always wins when asking for a service**.

| **Cardinality** | **static reluctant** | **static greedy**                             | **dynamic reluctant**                                        | **dynamic greedy**                                           |
| --------------- | -------------------- | --------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 0..1            | Ignore               | Reactivate to bind the better target service. | If no service is bound, bind to new target service. Otherwise, ignore new target service. | If no service is bound, bind to better target service. Otherwise, bind the better target service and then unbind the previously bound service. |
| 1..1            | Ignore               | Reactivate to bind the better target service. | Ignore                                                       | Bind the new service and then unbind the previously bound service. |

**IMPORTANT**: When re-binding, the bind callback method is called first and then the unbind callback method is called with the previously bound service. This reverse order allows the component to not have to handle the inevitable gap between the unbind and bind methods. However, this means that the unbind method must take care not to overwrite the newly bound service.

## Concurrency and Thread-safety
The bind and unbind methods can be called concurrently by Declarative Services and it is the authors responsibility to ensure internal thread safety within the methods. At minimum this requires that access to the service object is thread-safe.

## Exception Handling
If the bind/unbind methods throw an exception, it is caught by Declarative Services and an error message is logged. The service component activation and deactivation are not affected by exceptions from the bind/unbind methods.

# Getting Started
This section will walk through how to modify the files required to create service dependencies which use the dynamic reference policy.

This guide assumes that an existing Declarative Services bundle already exists or that the reader already knows the fundamentals of creating a Declarative Services bundle.

## Modify manifest.json to describe the service dependencies
Define the "policy" and "policy-option" keys and their values for each "reference" in the "references" section. This defines the bind and unbind behavior for each service dependency. Refer to the [Declarative Services manifest.json schema](https://github.com/CppMicroServices/rfcs/blob/master/text/0003-declarative-services.md#service-component-description-json-specification) for details.

"policy" - can have a value of either "dynamic" or "static" (the default value if "policy" is omitted)

"policy-option" - can have a value of either "greedy" or "reluctant" (the default value if "policy-option" is omitted)

The keys "policy" and "policy-option" are optional and can be omitted in which cause the default values will be used.

### Example
This manifest.json describes a service implementation of type sample::foo which implements the test::Interface2 service interface and requires the highest ranked service implementation of service interface test::Interface1.
```
{
    "bundle.symbolic_name" : "example",
    "scr" : {
        "version" : 1,
        "components" : [{
            "implementation-class": "sample::foo",
            "service": {
                "interfaces": ["test::Interface2"]
            },
            "references":[{
                "name" : "bar",
                "policy" : "dynamic",
                "policy-option" : "greedy",
                "interface" : "test::Interface1"
            }]
        }]
    }
}
```

## Implement the bind and unbind methods
The bind and unbind methods must be implemented within the service implementation class.

The bind and unbind methods must following specific naming and method signature conventions otherwise Declarative Services will not be able to find the correct bind/unbind methods.

The method signatures are:
```
void Bind<reference name>(const std::shared_ptr<ServiceInterface>&)
void Unbind<reference name>(const std::shared_ptr<ServiceInterface>&)
```
where _\<reference name\>_ is the value of the "name" key and _ServiceInterface_ is the value of the "interface" key, both of which are defined in the "reference" section of the manifest.json file.

### Example
This code implements the bind and unbind methods for the reference named "bar" (as defined in manifest.json listed above).
```
#ifndef _SERVICE_IMPL_HPP_
#define _SERVICE_IMPL_HPP_
​
#include <memory>
#include <mutex>
​
namespace sample {
​
class foo final : public test::Interface2
{
public:
  foo() = default;
  ~foo() = default;
​
  // The unbind and bind callback methods must be named using the following convention:
  // Bind<reference name>
  // Unbind<reference name>
  void Bindbar(const std::shared_ptr<test::Interface1>&);
  void Unbindbar(const std::shared_ptr<test::Interface1>&);
​
private:
  std::shared_ptr<test::Interface1> bar;
  std::mutex barMutex; // guard access to bar within bind/unbind callbacks
};
}
​
#endif // _SERVICE_IMPL_HPP_

/// cpp file...

#include "ServiceImpl.hpp"
​
namespace sample {
​
void foo::Bindbar(const std::shared_ptr<test::Interface1>& theBar)
{
  std::lock_guard<std::mutex> lock(barMutex);
  if (bar != theBar) {
    bar = theBar;
  }
}
​
void foo::Unbindbar(const std::shared_ptr<test::Interface1>& theBar)
{
  std::lock_guard<std::mutex> lock(barMutex);
  if (bar == theBar) {
    bar = nullptr;
  }
}
```
**NOTE**: When re-binding, the "bind" method will be called before the "unbind" method. The above example shows one way to ensure that the new bound service isn't overwritten with the previously bound service.

