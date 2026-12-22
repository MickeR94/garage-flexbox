# Exercise 1: Flexbox

## Introduction
An introduction to Flexbox in the fullstack development course at Lexicon. We have just started the frontend section of the course and this is the first exercise.
The goal of this exercise is to familiarise ourselves with Flexbox (and CSS) to style a site according to a reference image. The main requirement is to have the cars in the center of their respective parking spot.
The headline should be at the top in the center, with the parking spots directly beneith the headline. There should be a maximum of 4 spots in a row, no matter how wide the page gets. If the page gets smaller, the cars should be stacked on top of each other. 
This was done via the `flex-wrap: wrap;` funcitonality. 

Other than that, the borders should have a radius, I chose 10px. The parking spots should all be evenly spaced from each other. 


## Results
The cars/parking spots display desired behaviour. The colours does not match the reference image, which was not my concern for the assignment. The cars are in rows by 4. If the space gets too constrained (screen size is minimized) the cars will "spill over"
thanks to `flex-wrap`.

![Full sized window](screenshots/img1)
This image shows the web page with a full size window.



![Minimized window](screenshots/img2)

This image shows the web page when the window is minimized.
