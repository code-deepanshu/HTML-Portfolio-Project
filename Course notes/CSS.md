# Section 5 Introduction to CSS

34. CSS Selectors
Element select
H1{
	color : black
}

Class selector
.red-heading{
	color : red
}
`<h2 class="red-heading">Red</h1>`

ID Selector
#main {
	color : red
}
<h2 class="main">Red</h1>
This is different from class as IDs are unique

Attribute selector
P[draggable]{
	color : red
}

Universal selector
*{
	color : read
}

Section 6: CSS Properties
41. The CSS Box Model - Margin, Padding and Border

Section 7: Intermediate CSS

43. The Cascade - Specificity and Inheritance

44. Combining CSS Selectors

1. Grouping Selector (,)
<h1>Hello World</h1>
<p>This is a paragraph.</p>
<h2>Welcome</h2>

CSS
h1, p, h2 {
    color: blue;
}

2. Child Selector (>)
<div>
    <p>Hello</p>

    <section>
        <p>Welcome</p>
    </section>
</div>

CSS
div > p {
    color: red;
}

3. Descendant Selector ( )
<div>
    <p>Hello</p>

    <section>
        <p>Welcome</p>
    </section>
</div>

CSS
div p {
    color: blue;
}

4. Chaining Selectors
<h1 class="heading">Hello World</h1>
<h1>Welcome</h1>
<p class="heading">This is a paragraph.</p>

CSS
h1.heading {
    color: green;
}

45. CSS Positioning
46. [Project] CSS Flag
47. Tip from Angela - Nothing Easy is Worth Doing!

Section 8: Advanced CSS
48. CSS Display
49. CSS Float
50. How to Create Responsive Websites
51. Media Queries
@media (max-width: 480px) {
    body {
        background-color: lightgreen;
    }
}
Meaning: Apply light green background when screen width is 480px or less.
My remember line - another css giving, the limit is max till 480 px, apply this

@media (min-width: 480px) {
    body {
        background-color: lightgreen;
    }
}
Meaning: Apply light green background when screen width is 480px or more.



52. [Project] Web Design Agency Website
53. Tip from Angela - How to Deal with Procrastination

Section 9: Flexbox
54. Display: Flex
55. Flex Direction
56. Flex Layout
57. Flex Sizing
58. [Project] Pricing Table
59. Tip from Angela - Building a Programming Habit

Section 10: Grid
60. Display: Grid
61. Grid Sizing
62. Grid Placement
63. [Project] Mondrian Painting

Section 11: Bootstrap
64. What is Bootstrap?
65. Bootstrap Layout
66. Bootstrap Components
67. [Project] TinDog Startup Website