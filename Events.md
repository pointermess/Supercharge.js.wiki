#### Using Supercharge class

Adding events to Supercharge elements is very easy. You can simply create a method with the corresponding name and Supercharge.js will automatically bind the events for you.

```js
class Button extends Supercharge {
    onClick(e) {
        alert('Button clicked!');
    }
}
```

#### Using factory

You can do the same using the factory. Simply add a property with the event name and the factory will do the rest.

```js
let app = SuperchargeFactory.build({
    ...
    'onClick': function (e) {
        alert('Mouse Coordinates: ' + e.clientX + ' , ' + e.clientY);
    }
    ...
});
```