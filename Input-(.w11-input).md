**A text input allows the user to send text to a next action.** [Microsoft design documentation](https://docs.microsoft.com/en-us/windows/apps/design/input/)

![Preview](https://i.ibb.co/8szqVF1/image.png)
***
## Implementation
```html
<input type="text" placeholder="My input" class="w11-input">
```

If used in a [Wide Card (w11-wide-card)](https://github.com/ecnivtwelve/presqu11/wiki/Wide-Card-(w11-wide-card)), you need to add the `w11-card-element` class :
```html
<input type="text" placeholder="My input" class="w11-input w11-card-element">
```