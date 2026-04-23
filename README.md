# BEST Movies
#### Video Demo:  <https://youtu.be/ixsBqCRSUyU>
#### Description:

Best Movies, a web application powered by IMBD, created using python, javascript, HTML, jinja, css and bootstrap.
It has an index, a news tab and a recomendations tab as well as the power to login, logout and register.
It asks for at least a 6 letter password, once in, you can refresh the index tab to get 15 random diferent titles, with their year of
release and raiting,

This was a tricky command to came up with, cuz it combines two tables, and the ability to expand
dynamicaly the number of titles, it also provides the user with a link that outsources to youtube searching for the trailer of each movie.
The youtube search was made posible via this next bit of code : <a  href="https://www.youtube.com/results?search_query={{i.title}}+{{i.year}}+movie+trailer" target="_blank">
using jinja and a for loop that went throught all the information I sent via my return value in my app page.
I also researched for the way youtube links appear in the browser to be able to replicate a dynamic search and create the link
in place of the title.

To create this list I had to use the database movies.db, with an extra row added for users loggin.

The news tab has 5 articles, that have to be updated by the server side, all relating to movie realeases or awards, as well as the
streaming platform world.

the Recomendations tab outsources the information from imbd, it allows to see top 50 movies of the genre that was selected.
this window is really familiar with one in IMBD, I even used the same images for the links, the advantage of having it in BEST Movies,
is that it comes without all the distractions on the side that big websites always have.

For the index I used random generator number to get 2 sets of numbers inside a list (using the range factor),
afterwards I ordered the list in descending order to be able to plug it in my next bit of code.
then it came time to query the database with a dynamic query, using the two values previously generated, I put everything again in a list
and afterwards using a forloop I added everithing into a dictionary and created a variable that I could use in my HTML index file called mov.
Inside my index file I iterated trought all the information of mov and placed it into a table.

Regarding style I decided to kept it simple and didn't intruduced a lot of color into the html pages, I decision I made based on distraction factor.
I did changed the colors for the title and the navegation bar, As you can see, I recicled a lot of code from finance, because I find it pretty and usefull,
bootstrap also was of great help regarding style.

During the design fase I decided to go with cards for the movie news section, because I think they englove and highlight the important bits of information,
and they look easy to digest for the eye, I also was concerned with a visual hook that atrackted the viwer towards the news thats why I chose to use a card
also giving the user the power to leave the webpage and explore the link via the button READ.

For recomendations, I went with a grid of images that was resposive to the window getting smaller, I rescued the best part of imbd and placed it right
in the front of my page feed. 