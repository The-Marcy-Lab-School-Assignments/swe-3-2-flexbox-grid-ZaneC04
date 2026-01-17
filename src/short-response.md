# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Your Answer:**
- The **flex container** is the **parent element that holds the flex items**.
- A **flex item** is the **child of a flex container** and inherits the `display: flex` property. 

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

**Your Answer:**
- The **main axis** is the axis **where the flex items flow**; So if the main axis is horizontal, items will be arranged from left to right at the start of the container. By using `justify-content`, we can change the arrangement for the elements to start at the end, be centered, etc. 
- The **cross axis** is the axis **where the flex items will stretch across**; If the cross axis is vertical, the flex items will stretch from the top of the axis to down by default. We can use `align-items` to have the flex items stretch for the whole container, start at the end and stretch up the container, etc.  

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Your Answer:**
- **Flexbox** is used for arranging items in a singular row or column. For example, Flexbox can be used for a sidebar, where each element needs to be in a column, and use all the space in the side bar evenly.
- **CSS Grid** can be used for arranging items in multiple rows and columns. For example, you can use CSS Grid to display 9 images in a 3x3 grid for desktops and 1x9 grid for phones depending on the pixel size of the screen. 

## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

**Your Answer:**
- the `fr` unit stands for a fraction of the *available space* on the page. 
- `grid-template-columns: 1fr 2fr 1fr` would make 3 columns where the first and last column take 1/4 of the available space, and the middle takes 2/4.
## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

**Your Answer:**
- A **media query** allows programmers to implement **CSS properties** on a webpage based on the screen of the user. 
- Media queries are important for **responsive web design** as it allows websites to adapt to the user and allow usability on all devices. 
- Here is an example on a sidebar that appears for tablets or bigger devices: 
```css 
@media (min-width: 768px) {
  aside {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
}
```
## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Your Answer:**
- A **mobile-first design** refers to the responsive web design where mobile screens are designed first before larger screens. 
- The benefit of this is that mobile devices are more common than desktop for usage, so designing with mobile first allows more usability to the majority of users.  