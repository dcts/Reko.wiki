
# Reko Type Faces:
### Master Font
* font-family: 'Roboto', sans-serif; 
* font-weight: 400;
* font-weight: 500;
* font-weight: 700;
* font-weight: 900;
* color:  #5E5E5E; (Reko gray)

### Display Font
(Please don't use with out checking with @heyholmes)
* font-family: 'Quicksand', sans-serif;
* font-weight: 400;
* font-weight: 700;

# Brand Colors 
* Violet: #6966F6
* Dark Violet: #5A5766
* Green: #61E786
* Dark Green: #297A6A
* Gray: #5E5E5E 


### Button & Font classes

Start all buttons with this class:
* class=" bttn "

Then add a size:
* b-small
* b-medium
* b-large
* b-wide (you can add this to another size to make the button wider) 

Then choose a background color:
* b-white 
* b-gray 
* b-violet
* b-dark-violet 
* b-green
* b-dark-green

To change the font color add:
* t-white 
* t-gray 
* t-violet
* t-dark-violet 
* t-green
* t-dark-green

### EXAMPLES:

<img width="296" alt="Screen Shot 2019-05-30 at 12 15 25 AM" src="https://user-images.githubusercontent.com/4623868/58595181-0eeef480-8270-11e9-90ad-c21523df306e.png">

### THIS =
class = "bttn b-large b-wide b-violet"



# Master Containers for all pages:

```

<div class="background-container #CHOOSE COLOR CLASS">
   <div class="master-container"> 
     ##INSERT ENTIRE PAGE IN THESE TWO DIVS 
        
         <div class="paper-wrapper">
            ##THEN INSERT ANYTHING ON THE PAPER LIST IN THIS WRAPPER
         </div>

   </div>
</div>
```