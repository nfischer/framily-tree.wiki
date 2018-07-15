# Where this all started

During college, I volunteered to maintain my fraternity's "family tree:" a graph representing the big bro/little bro pairings of each member. For those who aren't familiar, each member of the fraternity is the "little bro" to exactly one other member of the fraternity (their "big bro"). A given member could have zero or more little bros.

I started out by creating a [Microsoft Office Visio](https://en.wikipedia.org/wiki/Microsoft_Visio) document, where I manually added a flowchart box for each new fraternity member. If I didn't have enough visual room for that member, I had to make room by moving everyone else. Not a fun process.

Because no one owns Visio, I shared this document as a PDF. Unfortunately, the Visio format meant that someone needs to own a copy of that software in order to update the data.

# Design goals

As graduation approached, I wanted to make this family tree data more shareable and easier to maintain. I brainstormed some ideas to improve the tree:

1. Easy to maintain/update
2. Easy to share
3. Interactive
4. Free to maintain (fraternities don't have money to allocate for servers)

To make it both interactive and shareable, it really needs to be a website. To keep it free, hosting on Github Pages seemed like a good option. As I was building this, a Google Spreadsheet seemed like a good interface to enter the data, and was easy to access.

Github Pages only lets you deploy static sites, so that meant I had to figure out how to build this without a backend, and still link it to a Google Spreadsheet in an easy-to-use manner.

## The resulting design

This is divided into a few different parts:

1. The [static site](https://nfischer.github.io/framily-tree/) (containing JavaScript code to generate the tree from the data)
2. A [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1h6dVJKtETWX3Kr9PT6EaLu0gGavdi8Gnj4IlX155pfY/edit?usp=sharing) holding the raw data (free & easy to use)
3. The tools to link these parts together (npm scripts to convert the Google Spreadsheet into JSON format and commit this JSON into the repo)

A nice aspect of this design is that updating the data is fairly straightforward:

 1. Edit the Google Spreadsheet as desired
 2. `$ npm run easyMode` (this command downloads data, commits into the repo, and deploys the site)

## Design consequences

One strength to this design is that data entry errors won't immediately break the site (deploys are not automatic, and can be easily rolled back with a `git revert`). On the other hand, it's non-intuitive that updating the data doesn't instantly update the family tree on the site (see [issue #1](https://github.com/nfischer/framily-tree/issues/1)). It also requires that the individual managing the data also has commit power in the repo (and understands commandline basics).