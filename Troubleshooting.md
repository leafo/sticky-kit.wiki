# Here are some common issues you might run into

**Please don't open issues for these**, this is expected behavior. If you open an issue with one of these problems without saying you read this guide it will be closed immediately.

## My ads/iframe/plugin based content flashes or get removed when it becomes sticky

stickykit uses a spacer element in place of the existing element to reliably take up the same amount of space in the dom when it sticks something. In order to add the spacer element when none is provided, it re-orders the dom, moving your element into the spacer element, leaving the spacer element in the place of the orginal elment.

Due to how plugins and iframes work, this may cause them to reload. If you want the dom hierarchy to be left alone you must provider a spacer element. Your markup should look something like this:

```html
<div class="sticky-parent">
  <div class="sticky-spacer">
    <div class="my-sticky-element">Hello world</div>
  </div>

  .. the rest of the page ...
</div>
```

When when instantiating the element you can then specify the spacer element:

```javascript
$(".my-sticky-item").stick_in_parent({
  parent: ".sticky-parent", // note: we must now manually provide the parent
  spacer: ".sticky-spacer",
});
```

If your element is stuck in a way such that a spacer element is not required (because the dom element did not originally take up any space in the flow of the page) you can disable the spacer by passing false:

```javascript
$(".my-sticky-item").stick_in_parent({
  parent: ".sticky-parent",
  spacer: ".sticky-spacer",
});
```


As always, you can find out how use sticky kit and it's parameters from the reference guide: <http://leafo.net/sticky-kit/#reference>