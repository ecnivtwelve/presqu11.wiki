**As shown in Windows 11's System Settings, these cards are used for easy navigation and selection.**
![Preview](https://media.discordapp.net/attachments/856933249636237332/899301030196559892/Wide_Control.png)
***
## Implementation
```html
<w11-wide-card>
    <img class="w11-icon" src="// card icon //">
    <w11-wide-card-text>
        <h3>Card Name</h3>
        <p>Card description</p>
    </w11-wide-card-text>
</w11-wide-card>
```
This one is also self-explainatory, just try it out by yourself.

##

**If you want to add a component to the right :**

![Preview](https://media.discordapp.net/attachments/856933249636237332/899300531154075678/Wide_Control.png)

You'll need to add `class="w11-card-element"` to the component you want to add, and then put it at the end of the wide card.
```html
<!-- For a button -->
</w11-wide-card>
    <!-- Card content -->
    <w11-button class="w11-card-element">Button</w11-button>
</w11-wide-card>
```