Here are the instructions for updating the data, which could include adding new members, fixing misspellings in existing members' names, or anything which changes the spreadsheet.

 1. Visit [the spreadsheet](https://docs.google.com/spreadsheets/d/1h6dVJKtETWX3Kr9PT6EaLu0gGavdi8Gnj4IlX155pfY/edit?usp=sharing) and edit the desired fields (or, add new rows on the end for new members).
    - **Note:** if you need edit permission, [just request it](https://support.google.com/docs/answer/6239515?hl=en&co=GENIE.Platform%3DDesktop). Send me an email separately to explain who you are and that you're in Theta Chi fraternity.
    - Be careful to spell names consistently. Specifically, make sure you spell the big's name the same way it's spelled for their own row. As a concrete example, the following would break the site because "Joe Smith" and "Joseph Smith" are spelled differently:

      name | big | pledgeclass
      ---- | --- | -----------
      Joe Smith | ... | Fall 2011
      Alex Brown | Joseph Smith | Fall 2011

    - It's OK to update old rows to change someone's name (ex. if they prefer a nickname). Just make sure to update every row with that person's name so the spreadsheet stays consistent.

 2. Download the new spreadsheet data into the git repository
    - If you're non-technical, ask me to do this for you.
    - `npm install`
    - `npm run getData` fetches the latest Google Spreadsheet data.
    - `npm run test` will perform some minimal testing on the data.
    - `npm start` will open a local HTTP server and launch your web browser. This lets you manually test that the new brothers show up in the family tree.
    - `git commit -am 'Update data'` will add the latest data into the repository history.
    - `git push origin main` will push the change to the public repository history (hosted on GitHub). You should manually check https://github.com/nfischer/framily-tree/actions to make sure the latest (top-most) test run passes (yellow means testing is in progress, green means testing passed). Note: the changes aren't live on the site yet.
    - `npm run deploy` makes the changes go live on the site.
 3. Changes may take up to 30 minutes to be visible. **TL;DR the simplest option is to just refresh the site after 30 minutes, and let me know if it still looks wrong at that point**. The more detailed explanation (I'm mostly writing this for my own reference) is:
    - At time of writing, GitHub pages uses `cache-control: max-age=600` to cache the website. This means that if you load the site in your browser, push the changes, and refresh your browser within 10 minutes (600 seconds), you'll still see the old data. You can workaround this by doing a "hard refresh" in your browser (in Google Chrome, hold the **shift** key and click the **refresh** button). But if you just wait 10 minutes, then these steps aren't necessary.
    - GitHub pages also uses a CDN (Content Delivery Network) which (if I remember correctly) can cache the site for up to 30 minutes. So even if you do a hard refresh, you might still get the old pages. You may be able to workaround the CDN cache by reloading the site with unique query parameters (ex. https://nfischer.github.io/framily-tree/?param=value). But once again, if you just wait 30 minutes then GitHub's CDN cache is usually updated automatically so this isn't necessary.

**Remember**, the [live site](https://nfischer.github.io/framily-tree/) won't have the data until you run `npm run deploy`.