# Writing binding activators
## Anatomy of an activator
A binding activator is what (in Knockout terms) would be called a binding handler. It has:

* A `name`
* An `activate` function
* A `deactivate` function (optional but recommended)
* An `activateAfter` property (optional)
* An `activateEarly` property (optional)
* An `activateLate` property (optional)

The `activate` function should set up subscriptions between the element and the ViewModel (and vice versa).

The `deactivate` function should dispose those subscriptions.

If an array of names of binding activators has been provided via the `activateAfter` property, teen this activator will not activate until after the named other activators. It will also deactivate before they are deactivated.

If `activateEarly` is set and is true then this activator will activate before any activators which are not marked as activating early.

If `activateLate` is set and is true then this activator will activate after any activators which are not marked as activating late.

## Bindings
A binding activator will initialise a binding upon an element, with a given model context. However, it also needs to receive some **parameters**. A combination of a binding activator and its parameters is a **binding**.

## Binding context
A binding context is the parameters, the model context, the HTML element upon which the binding handler is to be applied plus also a correction of all of the bindings which are applied to the element.

This binding context is supplied to the activator's findings as a parameter.

## Writing activator functions
Activator functions are most likely to:

* Get one or more observable streams from either the parameters (ideal) or the model context (less ideal, as less reusable) and subscribe to it in order to manipulate the element and its children
* Create one or more observable streams from DOM events or JavaScript events upon the element and subscribe to them to push state into either the parameters or model context.

For the latter, it would be appropriate to create subjects which listen to DOM events. This would be done via the [rxjs fromEvent] function.

[rxjs fromEvent]: https://rxjs-dev.firebaseapp.com/api/index/function/fromEvent