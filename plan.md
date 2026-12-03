Problem: I want to watch 11 christmas movies from now until Christmas and I want to create a tool that orders christmas movies based on how long (in minutes) they are so that I can have them all watched by 12/25. 


Questions to ask:
Do you want to keep the movies to a certain time limit? (No)
Do you want a checklist so when you are done watching them, they can be scratched off the list? (yes)
Do you want them ordered from longest to shortest or visa versa? (shortest to longest)
Do you want to tally them (00/00) as you check them off? (Yes)

Code Coach Questions:
Counter: Should the counter start at 0/11 and increase by one every time you check a movie?  (Unchecking the box will restore the title)
Deadline: Do you want the tool to simply display your movie list, or should it also show how many days remain until December 25? (I would like it to show how many days I have left)
Movie information: Will the 11 movie titles and their running times already be entered into your JavaScript code, or do you want someone to be able to add movies? (They will already be in the code)
Counter: Should the counter start at 0/11 and increase by one every time you check a movie?  (Yes and the top number should decrease if the box is unchecked)
Sorting: You answered shortest to longest in your planning questions, but your pseudocode says longest to shortest. Should the final order be shortest to longest?  (That was a mistake)



Planning Template
1. The request: Create a movie watching list
2. Questions to ask (with the answers): See above
3. Inputs: List of movies, time (length) in minutes, 
4. Steps: 
Create list with titles and times
Order movies from shortest to longest.
Create a check box
Create a counter to tally how many I have watched out of the total number of movies
Scratch out the movies once the box is checked
A “Days Until Christmas” counter in tool.
5. Outputs: 
Once a movie is watched and the box is checked, it is scratched out and tallied
Countdown for days left until christmas
6. Test cases 
Home Alone 1: 103 mins
Home Alone 2: 120 mins
Krampus: 98 mins
The Santa Clause 1: 108 mins
Charlie Brown Christmas: 25 mins
This Christmas: 117 mins
Christmas with the Kranks: 98 mins
Harry Potter (1st one): 152 mins 
Arthur Christmas: 98 mins
The Polar Express: 99 mins
The Christmas Chronicles: 103 mins
7. Pseudocode
For each movie on this list, sort them from shortest to longest
If the box is checked, then the movie should be crossed or grayed out
The bottom of the list should hold a tally of how many movies I have watched out of how many I wanted to watch in total
Top of the page should show how many days until Christmas
