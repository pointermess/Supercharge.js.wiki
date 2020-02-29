#### Using Supercharge class

```js
class Button extends Supercharge {
    onClick(e) {
        alert('Button clicked!');
    }
}
```

#### Using factory

```js
let app = SuperchargeFactory.build({
    ...
    'onClick': function (e) {
        alert('Mouse Coordinates: ' + e.clientX + ' , ' + e.clientY);
    }
    ...
});
```