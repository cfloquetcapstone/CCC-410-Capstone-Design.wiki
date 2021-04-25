### Summary of accomplishments, tasks worked on, tasks completed:
 - Given the shrunken timeframe I had however, I decided to leverage my existing python skills, as well as a helpful Python 3 Library I found on GitHub, and eventually after some research and development of my own finally began interacting with and fetching data from the BrickLink marketplace.
- I was able to successfully integrate the Python API to the existing label.py which takes an image and outputs the confidence and guessed ID, now it also includes the past six months' average sales data for guessed pieces.
 - I also developed a CLI for a user to interact with and choose the type of part they would like to search for, and plan on adding functionality for differing new/used pieces.
 - I've uploaded my [BrickLink API program](https://github.com/cfloquetcapstone/CCC-410-Capstone-Design/blob/master/fetch.py) named `fetch.py`, which includes functionality to search for three different classes of items (pieces, minifigures, and sets) but the latter two are likely something that I implement for my own enjoyment after graduation. 

### Issues encountered:
 - I dropped learning NodeJS because I'm not a CS major and I didn't have enough time to learn a whole new language just to do something I could easily do in Python way easier so that's exactly what I did. 
 - There is a small issue where for some pieces it will accurately predict the ID of the piece, but only show 55% confidence. I'm not sure whether this is a bug or just a product of the dataset, but I'm afraid to change anything until I have an idea of what's wrong. 

### Skills acquired:
 - I learned a ton about OAuth and retrieving information from nested dictionaries!
 - It's very interesting learning about different public APIs that people can use for any sort of purpose, whether it be getting a fresh list of CVEs to protect your own home network or interacting with your favorite media player. 

### Thoughts/ideas that may impact the next week of work on your Capstone:
 - I think the main next goal is to be able to clean up the UI for the user a little bit. This can be done in a variety of ways but I have some experience in tools other than pyplot and matplotlib, so I may pivot away from those given their unnatural GUI feel.
 - I would also like to fix the 55% confidence issue, but I'm not really sure where it's coming from as it seems to appear fairly randomly and the calculations are very accurate for other pieces.  