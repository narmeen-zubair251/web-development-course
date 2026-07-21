
##### Position Properties ########

1. position : static  (by default)
    a. when we donot apply any postion manually it is static by default .
    b. when we give top , bottom , left and right properties then it will not create any effect on static

2. position : relative 
    a. now we can give top , bottom , left and right properties to it.
       eg : if we have 4 boxes and we gave the relative position to box 2 and set the top direction , then it will move upwards according to top . and become a layer on box 1 .
    b. we can enable z-index to stack the element on to pof each other but we will have to give the position to that element first.

3. posotion : absolute 
    a. It positions itself relative to its nearest positioned ancestor (a parent element that has 
       any position other than static). 
    b. If no such ancestor exists, it positions itself relative to the entire document (body or html).

    position : absoulte (EXCEPTION)
    1.Transform  2.Filter  3.Perspective

    If any of these are applied to a parent, the child will also treat that parent element as a positioned element and can adjust according to it.

4. position : fixed 
    a. This pins an element to a specific spot in the browser window 
       (viewport). Even when the user scrolls the page, the element stays locked in that exact position.
    b. we can top , bottom directions according to the requirements.

5. position : sticky 
    a. The element behaves like a static element until the user scrolls to a defined threshold . 
    b. when the user scrolls it get stuck to a defined position while the user is scrolling.

6. 
