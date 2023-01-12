## Carousel height

The slideshow images caused the carousel to extend below the bottom of the browser window meaning that the captions were hidden. To resolve this max-height and object-fit styles were required

        <div class="carousel-inner" role="listbox" style="max-height:900px !important; object-fit:cover;">

## Navbar search location and mobile layout

The Bootstrap template navbar has a search element contained within the collapsed navbar element which means that you need to select the burger menu on mobile to see the search bar. This is not what we wanted for the layout so instead we moved the input form out into a flex div between the navbar-brand and navbar-toggler. The search bar doesn't extend for the available width though, couldn't figure out why

## Navbar brand enlarging the first letter

We thought it would add visual appeal to display the first letter of energise larger and in a different colour to the rest of the brand. Sounds good, right !? Anyway, setting a font-size:2em had the desired effect however this also introduced a large border above and below the rest of the navbar (not what was required). This was addressed by setting a line-height and then setting the alignment for the text thus

        font-size:2em; vertical-align:text-bottom; line-height:40px;
