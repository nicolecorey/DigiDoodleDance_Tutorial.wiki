Welcome to the DigiDoodleDance Tutorial! `
DigiDoodleDance is a pixel art creator using HTML canvas and JavaScript with a few functions included.`

## Requirements for Tutorial
* Basic Understanding of HTML/CSS & JavaScript
* Basic Understanding of MVC(Model-View-Controller) applications
* Microsoft Visual Studio 2022

## Learning Outcomes
* Inserting canvas tags into HTML
* Using Javascript to manipulate canvas pixels, change colors and fill canvas
* Using Javascript to save your drawing as a PNG image to your local computer

## Table of Contents
* Tutorial Overview
* Getting Started
* Adding The HTML Canvas Element
* Manipulating Canvas Element with JavaScript
> 1. Drawing Functionality
> 2. Pixel Size Functionality
> 3. Clear Functionality
> 4. Save Functionality
* Assessment Link
* Resources and References
## Tutorial Overview
> This is a tutorial to create a pixel art editor using canvas in HTML. The editor will display a blank interactive canvas that the user will be able to create drawings on. It includes a handful of pre-selected colors to choose from, and a color wheel to pick the perfect color. We will include a draw, clear, fill, and save option. The clear option essentially erases everything that is currently on the canvas so you can start over. The fill option will let you fill the entire canvas with a color. When you finish your drawing and select the “save” option, you will be able to save your image locally to a file on your computer.

## Getting Started
* First you will need to go to http://github.com/nicolecorey/DigiDoodleDance_Tutorial.
* Go to the code section of this repository and download a ZIP file of the tutorial.

![Screenshot 2023-10-31 194923](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/0f6e2442-381f-46a1-b88e-215b3d0d100c)

* Extract the files, then open the Project solution in Visual Studio.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/7d975018-d8eb-4b98-b044-f3324bc1018c)

* Note - The View for Pixel has been added, but there is nothing set up to view the page yet.
* Add Pixel view to to Controllers/HomeController.cs.

     ![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/ccdec658-0413-4fc8-ac82-1737a68222a1)

Add the following code:

      public IActionResult Pixel()
        {

            return View();
        }

* Add a Link in the Views/Shared/_Layout.cshtml

     ![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/ad5c67d2-f47a-470d-92b5-274a88351d06)

Add the following code:

     <li class="nav-item">
          <a class="nav-link text-dark" asp-area="" asp-controller="Home" asp-action="Pixel">Pixel Art</a>
      </li>

**Optional*** - Adding the font-awesome library to the App
* Add the Client side library to the application.

![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/5d8cbc6d-3e7f-45a3-b1fd-5381d308ddd8)
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/bca8c4b9-3be3-42e9-9579-0d999b5d52ad)

* Add link reference to the new font-awesome library.

     ![Screenshot 2023-11-05 154822](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/cc86cb1d-e296-46d8-9b5b-42226e0edb7a)

Add the following code:

     <link rel="stylesheet" href="~/lib/font-awesome/css/all.min.ss" />     

## Adding the HTML Canvas Element
* Edit the Views/Home/Pixel.cshtml and add in a canvas element - Give it an id so we have something to pass into the JavaScript function, set height and width, and add a border.

     ![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/5bc46cf9-236f-4032-8f79-5354635986d9)

Add the following code:

      
     <h1>Pixel Art Creator</h1>
     <h2>Design Canvas</h2>

     <canvas id="pixelCanvas" style=" width:400px; height:400px; border:2px solid black;"></canvas>

* Let's add the rest of the HTML elements that contain id's and values for the various changeable items on the Canvas.
> * The buttons will use a JavaScript click function to do various functions depending on the button clicked.
> * The pixelSize input will change whenever the input bar is changed.
> * The colorPicker input will change the selected color when the input is changed.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/f3795bf9-3f30-4065-a944-e49beefad514)

## Manipulating Canvas Element with JavaScript

Now that we have some variables to pass into JavaScript, lets start building out the function with event listeners in the wwwroot/js/site.js page.
* Lets start with a function called makeGrid(), where we will end up adding everything that will happen in the canvas.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/fbef93fc-9a5b-4383-b983-383de9b87bdd)

* Lets pass in the majority of our variables so we can initialize them and use them with event listeners.
> * let drawing=false; initializes a new variable we will use to know if the user is currently drawing on the canvas.
> * pixelSize is used to parse pixelSizeInput in to an integer value so it can be used for lineWidth later on.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/4fedde10-c9ac-4b36-ab56-dcf7d75259af)

### Drawing Functionality

Now we can start building out event listeners, based on changes that are made to Pixel.cshtml.
* First we will make listeners for mouse events, that set drawing to either true or false.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/868a1a61-fc8e-4a81-bb1d-5fe397d10ae7)

* Now we can add the main drawing event listener.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/46b4a618-cec2-4a05-8c9b-21e42439d9b2)

### Pixel Size Functionality

* To make the size change when the input changes, we must make an even listener for that input.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/1add0ba3-eaae-4e99-8e7d-2ca1fcf6b796)

### Clear Functionality
* To clear the canvas, we will get an event listener for the Trash icon button, and when it is clicked we will fill the canvas with white.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/1dc7168c-be1e-469d-8aab-3129ca80e47c)

### Fill Functionality
* To fill, we will do basically the same thing as for clear, but we want to fill it with the currently selected color.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/5b020aa1-002e-4923-bf54-4388b3a24898)

### Save Functionality
* To save the canvas as an image locally, you have to do a few things to convert it and save it, the processes are explained in the comments of the following image.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/174c5c81-6129-4812-8e47-39f611036e0f)

* Now call makeGrid() below the function to initialize the function when the page is loaded.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/1837164a-f2b7-481e-8fa9-4f797944421d)

Save all the changes made and test the app. It should look like this on the Pixel Art page.
![image](https://github.com/nicolecorey/DigiDoodleDance_Tutorial/assets/77303150/65baf4a4-1696-4b21-9f0b-a136b089b15e)

# Adding Styling/CSS
* To add styling and CSS to the page,  you will need to add the Robot.png to the Index.cshtml page.

[Pixel Robot](https://media.discordapp.net/attachments/1166481415186161716/1171562645166497792/Untitled.png?ex=655d21bd&is=654aacbd&hm=314383960f7f67f08805124346a2242611fff8226a57a6a534edc729a940c811&=&width=600&height=600)

Add the following code to the Index.cshtml page:

<div class="center">

    <img src="~/images/Robot.png" alt="Robot painting" style="width:500px;height:500px;" />
    </div>

# Test Your Knowledge
* Please take a moment to take this 10 question quiz to assess your knowledge of the DigiDoodleDance app. This quiz is made up of multiple choice and true/false questions.

[DigiDoodleDance Quiz](https://docs.google.com/forms/d/1EMvdvu7Wb_VxML7ebFU5Chazdzswz5X1Mjv-xpHnqdM/edit)

## Resources and References

W3Schools - https://www.w3schools.com/js/default.asp