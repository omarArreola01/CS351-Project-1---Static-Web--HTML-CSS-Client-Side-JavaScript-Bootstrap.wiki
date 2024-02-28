Welcome to the CS351-Project-1---Static-Web--HTML-CSS-Client-Side-JavaScript-Bootstrap wiki!

Link to the homepage website: [Homepage](http://csweb01.csueastbay.edu/~kv1975/Project%201%20Web%20Dev/homepage.html)


Demo Video: https://youtu.be/7l9HJTVBvus



Description of CSS and Bootstrap: 

In the project, I used various elements from Bootstrap to create my code. First, on the homepage.html I used a carousel to swipe through a set amount of images as time passed. This HTML code defines a carousel using Bootstrap's Carousel component. 

First:

`<div id="carouselExampleSlidesOnly" class="carousel slide" data-ride="carousel"> `This is the main container for the carousel. It has an ID of "carouselExampleSlidesOnly" and classes "carousel" and "slide". The attribute data-ride="carousel" indicates that the carousel should automatically cycle through the slides.

`<div class="carousel-inner">` This is where the slides of the carousel are placed. It contains several `<div>` elements with the class `"carousel-item"`, each representing a slide in the carousel. The first slide `(<div class="carousel-item active">)` has the "active" class, indicating it is the first slide shown.

Each `<div class="carousel-item">...</div>` contains a <img> tag with the class "d-block w-100" which ensures that the image fills the width of its container. Each image (<img>) has a source src pointing to different image files (e.g., "photos/p_12.jpg", "photos/p_10.jpg", etc.), and an alt attribute providing alternative text for the image.

Second for the navigation bar:

The code represents a responsive navigation bar built using the Bootstrap framework. What it consists of:

Branding link `(<a class="navbar-brand">)` leading to "home.html".
Toggler button `(<button class="navbar-toggler">)` for collapsing/expanding navigation links on small screens.
Collapsible navigation links `(<div class="collapse navbar-collapse">)` targeted by the toggler button.
List of navigation items `(<ul class="navbar-nav">)` aligned to the right (ms-auto):
"Shop" link `(<a class="nav-link">)` leading to "shop.html".
"Account" link `(<a class="nav-link">)` leading to "account.html".
This code it creates a navigation bar with branding, collapsible navigation links, and two navigation items for "Shop" and "Account".

For javascript code was created for the validation of user inputs. This HTML code represents a form for creating a user account.

The form includes fields for the user to input:
Username
Password
Email
Street
City
State
Zip code
Phone number

Each input field has a corresponding label and placeholder text to guide the user.
The password field has a validation requirement: it must be at least 6 characters long. This validation message is initially hidden but will be displayed if the condition is not met. Similarly, the email, street, city, state, zip code, and phone number fields have validation messages for specific formats or requirements, which are initially hidden but will be displayed if the input does not meet the criteria. The form includes a "Create Account" button to submit the user's information. There's an `onsubmit` attribute in the form tag, calling a JavaScript function named `validateForm()`. This function is likely responsible for validating the form inputs before submission and returning true if the form is valid and false if there are errors.
