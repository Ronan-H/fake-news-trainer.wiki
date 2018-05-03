## Welcome to the Fake-News-Trainer wiki!

Fake News Trainer is an Ionic app I created for the Mobile Applications Development module of my college course.

The app is a game that pulls real headlines from [/r/nottheonion](http://www.reddit.com/r/nottheonion), and fake headlines from [/r/theonion](http://www.reddit.com/r/theonion) on [Reddit](http://www.reddit.com). /r/nottheonion is a subreddit for articles that are so bizarre they're hard to believe, and /r/theonion is a subreddit for the fake news outlet The Onion, which makes up fake stories for the purpose of comedy, and perhaps to trick people.

The user's job is to try and figure out which headlines are real and which are fake.

### Known issues
* Although a sound effect _should_ play after clicking a headline (a _ding_ or a _buzz_ depending on if the user was right or wrong), the effect seems to only play in the browser after running **ionic cordova run browser** (where other parts of the app seem to not work). The sound effects didn't play with Ionic DevApp on Android either.

**Note:** About 3 commits are missing between _Initial commit_ and _Moved files back into G number directory_ after I accidentally made the G number directory the root and removed the commits in the process of fixing it.