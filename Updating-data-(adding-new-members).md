Here are the instructions for updating the data, which could include adding new members, fixing misspellings in existing members' names, or anything which changes the spreadsheet.

 1. Visit [the spreadsheet](https://docs.google.com/spreadsheets/d/1h6dVJKtETWX3Kr9PT6EaLu0gGavdi8Gnj4IlX155pfY/edit?usp=sharing) and edit the desired fields (or, add new rows on the end for new members).
    - **Note:** if you need edit permission, [just request it](https://support.google.com/docs/answer/6239515?hl=en&co=GENIE.Platform%3DDesktop).
 2. Download the new spreadsheet data into the git repository
    - If you're non-technical, ask me to do this for you.
    - `npm install`
    - `npm run getData` fetches the latest Google Spreadsheet data
    - `npm start` will open a local server and show what the family tree looks like (make sure to open devtools in your browser to check for any console warnings)
    - `git commit -am 'Update data'` will add the latest data into the repository history.
    - `npm run deploy` will deploy the new data onto the live site
    - Or, wrap the last 4 steps into 1 with `npm run easyMode` (Note: only use this if the data change should be safe)

**Remember**, the [live site](https://nfischer.github.io/framily-tree/) won't have the data until you run either `npm run easyMode` or `npm run deploy`.