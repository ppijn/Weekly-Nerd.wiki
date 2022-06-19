CSS is what gives your website the design and styling that you want to give it. It does wonders in creating nice hover effects, or create a perfectly responsive design without having to do much at all. However, CSS can be used for so much more little things you probably haven't looked at. In this article we are going to show you the many wonders CSS can give you and how you can implement it into your websites. 

## 3D

Not only can you give your website an unique look but you can also add even more flair to your website by adding 3d objects. 3D is something that sounds very scary and hard to create but actually its not as hard as people think it is. CSS gives the developers many elements that we can use to create the perfect 3d objects. Lets dive a little bit deeper into these elements.
To create a 3D object you want to look at these elements:

**Tranform:** 

The transform element is the most important one if you would like to create a 3d object. Using the transform we can do all sorts of things to an object, like for example, we can scale, rotate, shift and squash it.
- `Rotate`: Using the Rotate element we can chose how much we want it to rotate around. We can specify it more using the degrees. 
- `Scale`: Scale can make the object scale up or down, for example, on hover I want the object to enlarge a little bit, I can use scale(1.1).
- `Translate`: Defines the translations of the x- ,y- z-axis of an object.
- `Perspective`: The most important one, is perspective. If you don't give the object any perspective, it will never be 3d. When you give the object perspective it means you give it a depth of feel. The lower you give the perspective the wider of a view your object will get. think about it being the horizon. the closer it gets to you the smaller your view, but the farther away you go the smaller objects will look. 

Now that we know how to create 3d objects. We can do many great things with them like, for example, animations.

## Animations

CSS Animations are really great since they are much more performance based and a lot of fun to do. CSS animations are done using keyframes and there are endless of animations and sequences you can do to spice up your website. We will look at some basic things you need to do to start you CSS animation journey. 

Animation in CSS are a little bit complicated at times but once you understand the basics it gets easier and easier. But what are the basics? Well, every CSS animation starts with the @keyframes tag. We will show you a very basic but fun animation, changing the color of an object. The first the we need to do is gives the animation a name. Once you have given it a name we can decide what we want to change the color of, in this case we are going to do the background color. We want the background to go from red to yellow. The CSS code will look a little like this:
```
@keyframes color {
  from {background-color: red;}
  to {background-color: yellow;}
}
``` 
Now that we have set the animation style, we have to give the animation to an object like for example the 3d object or a button. We have a few elements that we can give the object that are connected to the animation.
- `Name`: Specify the name we gave our animation so that we know it's connected.
- `Duration`: Specify how long we want the animation to take.
- `Direction`: Specify if you want it to be played backwards, forwards or infinite.
- `Timing Function`: Specify how you want the animation to move: ease, ease-in, ease-out, ease-in-out.

Once you have added these properties we can see our website coming to live much more and impress a lot of people with out newly learned skills.

## Conclusion

CSS is not only good for styling, accessibility, responsiveness etc. but it can also be great fun. By playing around with different elements and properties we can give our website cool animations on 3d objects or animations on buttons and many more great things. Don't try to stick to much to the basic styling but try and challenge yourself to add new things to every website and see how much your design improves and make coding more fun for yourself!








### **Sources:**
- [3dCube](https://3dtransforms.desandro.com/cube)
- [Translate3d](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/translate3d)
- [Scale](https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/scale)
- [Animation](https://www.w3schools.com/css/css3_animations.asp)

