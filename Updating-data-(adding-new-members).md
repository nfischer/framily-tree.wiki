It's fairly easy to add new members to the family tree. You can also follow these same steps to fix misspellings, update to use someone's preferred nickname, or whatever changes you need to make.

## Your part

1. Request **edit access** for [the spreadsheet]. You can just email me at ntfschr@gmail.com and briefly explain who you are and that you're in Theta Chi fraternity at UCLA.
2. Once I grant edit access, visit [the spreadsheet] and add rows at the end of the doc for new members.
    - If you're deleting rows, let me know why over email (there could be good reasons for this, but I have to ask in case this was an accident).
3. **Note:** be careful to spell names consistently. Specifically, make sure you spell the big's name the same way it's spelled for their own row, and make sure you use consistent names/nicknames. As an example, the following would break the site because "Joe Jones" and "Joseph Jones" don't match (one row uses a nickname):

    name | big | pledgeclass
    ---- | --- | -----------
    Joe Miller | ... | Fall 2011
    Alex Brown | Joseph Miller | Fall 2011

    - To help get this right, the spreadsheet will actually autocomplete the Big's name (Column B) based on the values you've already filled in Column A. Just start typing a few letters of the Big's name and you'll see a suggestion to autofill.
    - It's OK to update old rows to change someone's name (like if they prefer a nickname). Just make sure to update every row with that person's name so the spreadsheet stays consistent.
4. In the top toolbar of the google sheet, there should be a menu option saying "Framily Tree". Once you feel satisfied with your edits, hit the **"Update Website"** option to update the data on the site.
    - The "Validate Spreadsheet" option checks for any typos or errors in the spreadsheet, highly recommend running this as you edit to make sure you don't make any errors, but the next menu option runs this as well anyways to double check before updating the live site. Any errors will be marked in red on the spreadsheet.
    - The "Update Website" option will validate the data in the spreadsheet, then call the GitHub API to activate a workflow to pull the spreadsheet and update the data in the repository (where the code is hosted).

<img width="721" height="109" alt="image" src="https://github.com/user-attachments/assets/56507753-7f62-4255-80dd-cca178ae4ad4" />

_Upon your first use of this menu, you may run into a pop-up asking you to authorize the script to run. Follow through and grant all permissions! This will let the Google App script run to let us update the site. See photos below as a walkthrough._

- Follow through with the pop-up asking to authorize
- Select your Google Account that you have editor access with
- It's going to say Google hasn't verified the app and try to get you to go back to safety, instead hit the **Advanced** option
- Select the "Go to Theta Chi Brothers (unsafe)" option
- Grant ALL of the permissions and checkboxes necessary

<img width="1100" height="auto" alt="image" src="https://github.com/user-attachments/assets/c3a57e35-6865-4392-ab24-5219785e25c1" />
<img width="420" height="auto" alt="image" src="https://github.com/user-attachments/assets/f7db0145-a0af-43bf-984d-476f259d3d0b" />
<img width="420" height="auto" alt="image" src="https://github.com/user-attachments/assets/9dc4623c-cea5-4a82-81e6-c341e4730339" />
<img width="420" height="auto" alt="image" src="https://github.com/user-attachments/assets/7e49d4b6-08ac-4467-9045-db649828faef" />
<img width="420" height="auto" alt="image" src="https://github.com/user-attachments/assets/53b8f9d0-fdc9-4306-9c97-dde5ddbe6618" />


_If these steps don't seem to work, send me an email so I can look into it!_

## My part

This isn't too hard for me to do, I'm just writing down these notes so I don't forget. If you're a technical person and you're feeling up to it, feel free to try this out yourself and create a GitHub Pull Request.

In a terminal:

```shell
git pull origin main
npm install
# Pull down the spreadsheet data, convert this to a JSON file.
npm run getData
# This performs some minimal consistency testing on the spreadsheet data. This
# catches most typos.
npm test
# Start a local HTTP server and launch your web browser. You can manually test
# that the new brothers show up in the family tree where you expect.
npm start

# If everything looks good, then (1) commit the changes, (2) push to the main
# branch, (3) deploy the changes to the website.
git commit -am 'Update data'
git push origin main
npm run deploy
```

## Now go check the website

Changes may take up to 30 minutes to be visible. **TL;DR the simplest option is to wait 30 minutes and then visit https://nfischer.github.io/framily-tree/. The latest updates should be visible in the website at that point. Let me know if anything looks wrong.**

The more detailed explanation (I'm mostly writing this for my own reference) is:

- At time of writing, GitHub pages uses `cache-control: max-age=600` to cache the website. This means that if you load the site in your browser, push the changes, and refresh your browser within 10 minutes (600 seconds), you'll still see the old data. You can workaround this by doing a "hard refresh" in your browser (in Google Chrome, hold the <kbd>shift</kbd> key and click the **refresh** button). Or just wait 10 minutes, then these steps aren't necessary.
- GitHub pages also uses a **CDN** (Content Delivery Network) which can cache the site for up to 30 minutes. So even if you do a hard refresh, you might still get the old family tree. You may be able to workaround the CDN cache by visiting https://nfischer.github.io/framily-tree/?refresh=true. The `?refresh=true` part at the end is called a URL query parameter: using any URL query parameter with any value is enough to trick GitHub's CDN into refreshing its cache, so `?foo=bar` works just as well. But as before, if all of this is too complicated then you can just wait 30 minutes and it should solve itself.

[the spreadsheet]: https://docs.google.com/spreadsheets/d/1h6dVJKtETWX3Kr9PT6EaLu0gGavdi8Gnj4IlX155pfY/edit?usp=sharing