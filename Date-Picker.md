# Date Picker
Monthly can also function as a date picker by simply setting some options! Let's get started.

### HTML
By default, Monthly will automatically fill whatever container it's in. Because of this, it may be useful to wrap both Monthly and the input within an element that has a smaller width.

    <div style="display:inline-block; width:250px;">
        <input type="text" id="mytarget" value="Select Date">
        <div class="monthly" id="mycalendar2"></div>
    </div>

### JS
You'll need to let Monthly know that you'd like it to function as a date picker, and then how the date picking should work. Below is an example of the common options you would need to set.

    $('#mycalendar2').monthly({
        mode: 'picker',
        // The element that will have its value set to the date you picked
        target: '#mytarget',
        // Set to true if you want monthly to appear on click
        startHidden: true,
        // Element that you click to make it appear
        showTrigger: '#mytarget',
        // Add a style to days in the past
        stylePast: true,
        // Disable clicking days in the past
        disablePast: true
    });