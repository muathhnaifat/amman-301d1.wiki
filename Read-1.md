# **Responsive Web Design**
The Internet took off quicker than anyone would have predicted,
growing like crazy. Now ,for the past few years,
mobile growth has exploded onto the scene.
The growth of mobile Internet usage is also far out pacing that of general Internet usage growth.
These days it is hard to find someone who doesn’t own a mobile device, or multiple,
connected to the Internet. In the UK there are more mobile phones than people,
and should trends continue mobile Internet usage will surpass that of desktop Internet usage within the year.
With the growth in mobile Internet usage comes the question of how to build websites suitable for all users.
The industry response to this question has become responsive web design, also known as RWD.

# **Responsive Overview **
Responsive web design is the practice of building a website suitable to work on every device and every screen size,
no matter how large or small, mobile or desktop.
Responsive web design is focused around providing an intuitive and gratifying experience for everyone.
Desktop computer and cell phone users alike all benefit from responsive websites.
Responsive vs. Adaptive vs. Mobile 
For some the term responsive may not be new, and others might be even more acquainted with the terms adaptive or mobile.
Which may leave you wondering what exactly is the difference between all of them.
Responsive and adaptive web design are closely related, and often transposed as one in the same.
Responsive generally means to react quickly and positively to any change,
while adaptive means to be easily modified for a new purpose or situation, such as change.
With responsive design websites continually and fluidly change based on different factors,
such as viewport width, while adaptive websites are built to a group of preset factors.
A combination of the two is ideal, providing the perfect formula for functional websites.
Which term is used specifically doesn’t make a huge difference.
Mobile, on the other hand, generally means to build a separate website commonly on a new domain solely for mobile users.
While this does occasionally have its place, it normally isn’t a great idea.
Mobile websites can be extremely light but they do come with the dependencies of a new code base and browser sniffing,
all of which can become an obstacle for both developers and users.
Currently the most popular technique lies within responsive web design,
favoring design that dynamically adapts to different browser and device viewports,
changing layout and content along the way. This solution has the benefits of being all three, responsive, adaptive, and mobile.

Flexible Layouts
Responsive web design is broken down into three main components, including flexible layouts, media queries, and flexible media. 
The first part, flexible layouts, is the practice of building the layout of a website with a flexible grid, 
capable of dynamically resizing to any width. Flexible grids are built using relative length units, 
most commonly percentages or em units. 
These relative lengths are then used to declare common grid property values such as width, margin, or padding.

Relative Viewport Lengths

CSS3 introduced some new relative length units, specifically related to the viewport size of the browser or device. 
These new units include vw, vh, vmin, and vmax. Overall support for these new units isn’t great, but it is growing. 
In time they look to play a large roll in building responsive websites.
Flexible layouts do not advocate the use of fixed measurement units, 
such as pixels or inches. Reason being, the viewport height and width continually change from device to device. 
Website layouts need to adapt to this change and fixed values have too many constraints. Fortunately, 
Ethan pointed out an easy formula to help identify the proportions of a flexible layout using relative values.
The formula is based around taking the target width of an element and dividing it by the width of it’s parent element. 
The result is the relative width of the target element.

Media Queries

Media queries were built as an extension to media types commonly found when targeting and including styles. 
Media queries provide the ability to specify different styles for individual browser and device circumstances, 
the width of the viewport or device orientation for example. 
Being able to apply uniquely targeted styles opens up a world of opportunity and leverage to responsive web design.

Mobile First

One popular technique with using media queries is called mobile first. 
The mobile first approach includes using styles targeted at smaller viewports as the default styles for a website, 
then use media queries to add styles as the viewport grows.
The operating belief behind mobile first design is that a user on a mobile device, commonly using a smaller viewport, 
shouldn’t have to load the styles for a desktop computer only to have them over written with mobile styles later. 
Doing so is a waste of bandwidth. Bandwidth that is precious to any users looking for a snappy website.
The mobile first approach also advocates designing with the constraints of a mobile user in mind. 
Before too long, the majority of Internet consumption will be done on a mobile device. 
Plan for them accordingly and develop intrinsic mobile experiences.

Viewport

Mobile devices generally do a pretty decent job of displaying websites these days. 
Sometimes they could use a little assistance though, particularly around identifying the viewport size, scale, and resolution of a website. 
To remedy this, Apple invented the viewport meta tag.

Flexible Media

The final, equally important aspect to responsive web design involves flexible media. 
As viewports begin to change size media doesn’t always follow suit. 
Images, videos, and other media types need to be scalable, changing their size as the size of the viewport changes.
One quick way to make media scalable is by using the max-width property with a value of 100%. 
Doing so ensures that as the viewport gets smaller any media will scale down according to its containers width.

# **Floats**
What is "Float"?
Float is a CSS positioning property. To understand its purpose and origin, we can look to print design. 
In a print layout, images may be set into the page such that text wraps around them as needed. 
This is commonly and appropriately called "text wrap". Here is an example of that.
In page layout programs, the boxes that hold the text can be told to honor the text wrap, or to ignore it. 
Ignoring the text wrap will allow the words to flow right over the image like it wasn't even there. 
This is the difference between that image being part of the flow of the page (or not). Web design is very similar.
In web design, page elements with the CSS float property applied to them are 
just like the images in the print layout where the text flows around them. 
Floated elements remain a part of the flow of the web page. 
This is distinctly different than page elements that use absolute positioning. 
Absolutely positioned page elements are removed from the flow of the webpage, 
like when the text box in the print layout was told to ignore the page wrap. 
Absolutely positioned page elements will not affect the position of other elements and other elements will not affect them, 
whether they touch each other or not.
What are floats used for?
Aside from the simple example of wrapping text around images, floats can be used to create entire web layouts.
Floats are also helpful for layout in smaller instances. Take for example this little area of a web page. 
If we use float for our little avatar image, when that image changes size the text in the box will reflow to accommodate
Clearing the Float
Float's sister property is clear. 
An element that has the clear property set on it will not move up adjacent to the float like the float desires, 
but will move itself down past the float. Again an illustration probably does more good than words do.
Clear has four valid values as well. 
Both is most commonly used, which clears floats coming from either direction. 
Left and Right can be used to only clear the float from one direction respectively. 
None is the default, which is typically unnecessary unless removing a clear value from a cascade. 
Inherit would be the fifth, but is strangely not supported in Internet Explorer. 
Clearing only the left or right float, while less commonly seen in the wild, definitely has its uses.
The Great Collapse :
One of the more bewildering things about working with floats is how they can affect the element that contains them (their "parent" element). 
If this parent element contained nothing but floated elements, the height of it would literally collapse to nothing. 
This isn't always obvious if the parent doesn't contain any visually noticeable background, 
but it is important to be aware of.
Collapsing almost always needs to be dealt with to prevent strange layout and cross-browser problems. 
We fix it by clearing the float after the floated elements in the container but before the close of the container.
Techniques for Clearing Floats :
1.The Empty Div Method
2.The Overflow Method
3.The Easy Clearing Method
Problems with Floats:
1.Pushdown
2.Double Margin Bug
Alternatives
If you need text wrapping around images, there really aren't any alternatives for float. 
Speaking of which, check out this rather clever technique for wrapping text around irregular shapes. 
But for page layout, there definitely are choices. Eric Sol right here on A List Apart has an article on Faux Absolute Positioning, 
which is a very interesting technique that in many ways combines the flexibility of floats with the strength of absolute positioning. 
CSS3 has the Template Layout Module that, when widely adopted, will prove to be the page layout technique of choice.
Grids :
he vast majority of websites out there use a grid. They may not explicitly have a grid system in place, 
but if they have a "main content area" floated to the left a "sidebar" floated to the right, it's a simple grid.
If a more complex layout presents itself, people often reach for a grid framework. 
They assume grids are these super difficult things best left to super CSS nerds. 
That idea is perpetuated by the fact that a lot of the grid systems they reach for are very complicated.
Context
A block level element is as wide as the parent it's inside (width: auto;). 
We can think of it as 100% wide. The wrapper for a grid probably don't have much to do with semantics, 
it's just a generic wrapper, so a div is fine.
Columns
Let's start with a practical and common need: a main content area being 2/3 the width and a sidebar being 1/3 the width. 
We just make two column divs with appropriate class names.
Clearing Context
The parent element will collapse to zero height since it has only floated children. 
Let's fix that by clearing it. These days all you need is this:
Gutters
The hardest part about grids is gutters. 
So far we've made our grid flexible by using percentages for widths. 
We could make the math all complicated and use percentages for gutters as well, 
but personally I don't like percentage gutters anyway, I like fixed pixel size gutters. 
Plus, we're trying to keep too much thinking out of this.
Outside Gutters.
CSS Floats Explained By Riding An Escalator
Your <div> is almost perfect. 
You decide to introduce some floats to fix the relationship between a few elements.
The next thing you know, your newly floated elements jump out of your carefully chosen order, 
and stick to the side of your div like a magnet. The phrase “unintended behavior” comes to mind.
I’ve personally spent hours trying to fully understand floats. 
I’d read an article and say, “Oh, this makes sense!” Then I’d return to my code, try it out and… fail. 
Back to the drawing board.
I’m going to do my best to spare you this fate.
Floats create alternate flows. This is the hardest part to understand. 
And once you introduce them, you then need to write your code so that it accounts for up to three flows: normal, 
left and right. This is a whole new set of rules, as opposed to manipulating the width of elements or their positioning.
Actually, floats are pretty similar to the dynamics of riding an escalator, 
and I am going to show how they can be used alongside the clear property to create crystal-clear relationships within divs. 
This way, the next time you try to use floats in your code, you won’t encounter any surprises.
Floats: Left and Right.
The Clear Property.
Scalable and Modular
Architecture for CSS
A flexible guide to developing sites small and large.
“SMACSS is becoming one of the most useful contributions to front-end discussions in years” *
I’ve been analyzing my process (and the process of those around me) 
and figuring out how best to structure code for projects on a larger scale. 
What I've found is a process that works equally well for sites small and large.
SMACSS (pronounced “smacks”) is more style guide than rigid framework. 
There is no library within here for you to download or install. 
There is no git repository for you to clone. 
SMACSS is a way to examine your design process and as a way to fit those rigid frameworks into a flexible thought process. 
It is an attempt to document a consistent approach to site development when using CSS. And really, 
who isn’t building a site with CSS these days?!
