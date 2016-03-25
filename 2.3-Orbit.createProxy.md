## `Orbit(this).createProxy(module)`

#### Description:
"In short, a proxy is a wrapper or agent object that is being called by the client to access the real serving object behind the scenes.". Orbit's [Proxy](https://en.wikipedia.org/wiki/Proxy_pattern) is an optional layer that you can .create in order to add middlewares to your module's calls.

When you call this method, the `Orbit` function should receive the object that you want to transform in a Proxy. And the `createProxy` method should receive the destination module (that you have previously created with [.createModule](https://github.com/hugeinc/orbit/wiki/Orbit.createModule)).

#### Example:
```javascript
import Orbit from 'orbit';
import Home from '/orbit/home';

angular.module('app.home')
    .service('HomeService', HomeService);

/*@ngInject*/
function HomeService($http) {
  Orbit(this).createProxy(Home);
  
  //...

  this.addMiddleware({
        action: Home.actions.FORMAT_TITLE,
        before: function(data) {
            return $http({
                method: 'GET',
                url: 'http://localhost:4000/posts'
            });
        }
    });
}
```

#### Returns:
In the above example, we passed the Angular's Service as a parameter to Orbit, and created a Proxy on top of the Home module. When you do that, the original Angular's Service will have on its "this":

* addMiddleware(middleware)
* Proxy.actions
* Proxy.doAction

The Proxy object is internal and you shouldn't have to call it. It is just for internal reference.

## addMiddleware(middleware)
#### Description:
The *middleware* parameter is an object that contains:
* The action you want to intercept.
* A before method that gets executed before the action call and its result becomes the parameter of your called action.
* An after method that gets executed after the action call and its result becomes the parameter of your final callback.

#### Example:
```javascript
{
  action: Home.actions.FORMAT_TITLE,
  before: function(data) {
    return $http({
      method: 'GET',
      url: 'http://localhost:4000/posts'
    });
  },
  after: function(data) {
    return data.replace('...','');
  }
}
```