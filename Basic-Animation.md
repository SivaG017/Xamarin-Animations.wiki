**xamarin have 4 basic animation**

that is
 * Translate
 * scale
 * Fade
 * Rotate

1. Translate

     Translate is moving object in one to another place.

     `await obj.TranslateTo (50, 500, 1000);`

     50 - is x position

     500 - is y position

     1000 - is duration time(default value is 250)

2. Scale

     It's change size of the object like bigger or smaller.

   ` await obj.ScaleTo (2, 2000);`

    2 - is a size of object (default value is 1)

    2000 - as well as it's duration of animation

3.Fade
 
   It's change the opacity of the object

   `obj.Opacity = 0;
    await obj.FadeTo (1, 4000);`

    first i change the opacity in 0 it mean hide the object then it showing with have a 4 second

4.Rotate

  rotate the object in clockwise

   `obj.RotateTo (360, 500);`

   360 - is a degree of the size.
  
   500 - is duration of the time.
