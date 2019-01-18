# Components of the module
## Services used
| Interface | Responsibility |
| --------- | -------------- |
| `GetsBindings` | Gets all of the HTML elements within a root element along with all of their binding declarations |
| `GetsActivatableBindings` | Given a viewmodel and binding declarations, converts them to bindings which may be activated |
| `ActivatesManyBindings` | Bulk-activates many bindings, essentially bringing them all online |
| `GetsAllHTMLElements` | Gets an ordered array of all of the HTML elements within a given root |
| `GetsElementBindings` | Gets all of the binding declarations for a given element |
| `GetsBindingActivator` | Given an identifier for a binding activator, gets that activator |

## Module boundaries
The library will be split up into interchangeable modules. I would like as little as possible to be dictated by the core.

## Core
This will contain only:

* The `applyBindings` function
* The `BindingsInitializer` class
* A parser for binding options
* Type definitions for core types
    * `BindingActivator`
    * `BindingContext`
    * `Binding`
    * `ProvidesBindingDom`
    * `ModelContext`
* Type definitions for services
    * **Bindings provider** - given an element, gets a collection of all elements and bindings which should be considered
    * **Binding context factory** - given the output from the bindings provider, gets a collection of matched binding & binding context
* It will also contain an implementation of the **bulk bindings activator**. Given a collection of bindings and binding contexts, activates them all. This is too small and simple to be worth putting in a separate package.

## Attribute bindings provider
This will get the bindings from the HTML attributes, such as a `data-bind` attribute (like Knockout).

It may wish to use a [DOM iterator](https://www.npmjs.com/package/dom-iterator) in order to walk through nodes.

This will need to read and parse the attribute values in order to create the binding instance.

## Unobtrusive bindings provider
This will be an alternative to the above, which will provide the bindings in a separate JavaScript object (the format must be decided-upon). This object will match HTML elements with their binding definitions and return the same kind of result as above.

It may also need a [DOM iterator](https://www.npmjs.com/package/dom-iterator) in order to discover elements to bind.

## Binding context factory
This will get the binding contexts for every binding.