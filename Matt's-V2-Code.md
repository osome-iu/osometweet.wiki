The code that I wrote so far is not meant to be utilized as a package but as a command-line script - some of it is also a work in progress. As a result, I thought it would be better to simply link to the GitHub page for these scripts so you can see what I've put together and decide what is useful and what is garbage 😄 . I used `argparse` so you should be able to call `python script.py -h` to get some help with using the script. Also, I tried to comment them heavily so they're clear but please let me know if you have any questions. - Matt

[Timed Filtered Streamer](https://github.com/mr-devs/my-NaN-scripts/blob/main/timed-twitter-streamer.py)
* A command-line script that runs a filtered stream for a specific length of time (indicated on the command line). Can take a file of matching rules. If no file is passed, the script requests information from the user at the command line, guiding them through what is needed.
* This script should work, however, it is not completed and needs to be edited to handle disconnections.

[User-Lookup](https://github.com/mr-devs/my-NaN-scripts/blob/main/user-lookup.py)
* A command-line script for pulling account information based on a list of user IDs passed in a file where each line is one unique Twitter user ID number.
* This works like a charm. Can pull 92800 users account information in approximately 2.5 - 3 minutes, then it pauses until 15 seconds after the HTTP response reset time (found via `header[x-limit-reset]`) 
