Here are the instructions for updating the data, which could include adding new members, fixing misspellings in existing members' names, or anything which changes the spreadsheet.

 1. Visit [the spreadsheet](https://docs.google.com/spreadsheets/d/1h6dVJKtETWX3Kr9PT6EaLu0gGavdi8Gnj4IlX155pfY/edit?usp=sharing) and edit the desired fields (or, add new rows on the end for new members).
    - **Note:** if you need edit permission, [just request it](https://support.google.com/docs/answer/6239515?hl=en&co=GENIE.Platform%3DDesktop). Send me an email separately to explain who you are and that you're in Theta Chi fraternity.
    - Be careful to spell names consistently. Specifically, make sure you spell the big's name the same way it's spelled for their own row. As a concrete example, the following would break the site because "Joe Smith" and "Joseph Smith" are spelled differently:

      name | big | pledgeclass
      ---- | --- | -----------
      Joe Smith | ... | Fall 2011
      Alex Brown | Joseph Smith | Fall 2011

    - You can also update old rows if you need to change someone's name (ex. if they prefer a nickname). Just make sure to update every row with that person's name (ex. update their name in the "big" column if they have any little bros).

 2. Download the new spreadsheet data into the git repository
    - If you're non-technical, ask me to do this for you.
    - `npm install`
    - `npm run getData` fetches the latest Google Spreadsheet data
    - `npm start` will open a local server and show what the family tree looks like (make sure to open devtools in your browser to check for any console warnings)
    - `git commit -am 'Update data'` will add the latest data into the repository history.
    - `npm run deploy` will deploy the new data onto the live site
    - Or, wrap the last 4 steps into 1 with `npm run easyMode` (Note: only use this if the data change should be safe)
 3. Changes may take up to 30 minutes to be visible. The hosting service (GitHub pages) has some builtin caching functionality. There isn't much I can do on my end about this, so the simplest option is to just wait for 30 minutes and refresh the site. If the site still looks unchanged after that, let me know and I'll investigate.

**Remember**, the [live site](https://nfischer.github.io/framily-tree/) won't have the data until you run either `npm run easyMode` or `npm run deploy`.