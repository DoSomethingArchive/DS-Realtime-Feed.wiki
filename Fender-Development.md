Naming scheme / conventions follows the same as all DS fender development. SASS is used (see /sass/main.scss) and automatically compiles to /public/css/main.css when you refresh the page. Fender JS is found within /public/js. When doing fender dev, it will probably be required at times to stop the slides from animating down so you can work on a specific one. To do this, type `stopSlideLoop()` in the browser console. 

# Adding a new slide
1. Insert a new div inside the body with the section class and slide-slidename. For example, the Welcome/DoSomething slide, 

`<div class="section slide-dosomething">`

Optionally you can include a `<div class="wrapper">` which will vertically align the content. 

2. Add the slide to main.js in the slides array. This will add it to the rotation queue. Make sure you place it in the same location as it is in the markup. So if it's the first slide, it should be the first item in the array. 

If your slide requires JS functionality create a new update function for it in main.js (Keep it grouped with the others & named updateTheSlideName). Then add it to the update() function, this will now run your function upon page load and an interval of every minute. 

If your slide requires some form of initialization or an external library to be loaded, please do so at the top of the jquery ready with the other initializations. 

3. You will probably have to add the slide class to the main.scss, you can do most of your development within here for your slide. Any custom components should be done outside of the slide class however. 

# Boxes
Boxes are used to in report backs & activity updates, but can be used for any purpose. To use boxes in your slide, create a new slide but add box-container to your div. For example,
`<div class="section slide-reportbacks box-container">`

Upon page load, the box component JS will automatically detect it, determine how many boxes it can fit, and fill it up with empty boxes. From your slides update function, you can call updateBox with the classes you want to apply (type), the content (<p> or <img>) and the container (jquery object of the div you're inserting into). For example, 

`var image = '<img src="' + reportback.src + '" />';`

`updateBox('reportback-image', image, $('.slide-reportbacks'));`

# Counters
To create a new counter add a <ul> to your section with the class "counter" and a custom ID. For example, 

```
<ul class="counter" id="member_counter">
```

Next goto your slides update function and call the updateCounter function. You should supply it a *string* for the number to display (convert an int to a string with toString()) and a jquery object which references the counter by its unique ID. 

```
updateCounter(totalMembers, $('#member_counter'));
```