## `Orbit(component).createModule()`

#### Description:
This function is the primary hook between your code and Orbit. It is a [Factory](https://en.wikipedia.org/wiki/Factory_(object-oriented_programming)) that returns an object formatted in the way Orbit needs your code to be, in order to help you refactor way less.

Assuming you already have your code organized in modules, each module have properties and methods, as usual. We propose that every method you want to be public have an "action". Actions are constants that are used to:
* Name your functions, instead of strings, which diminishes refactoring.
* Serve as unique "topics" in the Mediator.

When you pass your Feature or Component to Orbit and call "createModule", it will:
* Create a new object with all properties and methods of your original object.
* Convert your actions to [Symbols](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Symbol).
* Convert all your "action methods" to their symbol correspondent (eg. 'ONE'() will be Symbol('ONE')()).
* Register all your actions as "topics" in the [Mediator](https://github.com/hugeinc/orbit/wiki/Orbit.Mediator).
* Hook your "action methods" as callbacks of the registered actions.

#### Example:
```javascript
import Orbit from 'orbit';
import actions from './actions';

const MyComponent = Orbit({
  actions: actions,
  privateMethod() {...},
  [actions.ONE]() {...},
  [actions.TWO]() {...}
}).createModule();
```

#### Returns:
A new object, based on your original object.
```javascript
{
  actions: { ONE: 'Action description' },
  ONE() {...}
}
// will become
{
  actions: { Symbol('ONE'): 'Action description' },
  Symbol('ONE')() {...}
}
```