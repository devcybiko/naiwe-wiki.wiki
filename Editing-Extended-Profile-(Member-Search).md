> April: I made the edits, and it all looked good, until I deleted one item. Now the items are not listed in 3 columns, but in 1 big column. How do I fix this?

I spent time adding the code to implement 3-column display. AND, unlike most such implementations, it doesn't alphabetize horizontally (which I find maddening since most people scan top-to-bottom), I organized the data column-by-column. (a little humble-bragging on my part here).


> April: Also, I would like to pull all of the fiction and nonfiction items and put them in a separate category because they could refer to editing or writing. How do I do this?


You have to go to the Profile Fields and edit them. You'll likely want to separate the Skills into different groups. Then, you'll have to go to the Form and update it to show the new groups:

## Editing Profile Fields / Adding new Categories:

SideBarMenu -> My Sites-> Network Admin -> Users

SideBarMenu -> User -> Profile Fields 

ProfileFieldsPage -> Professional Tab (center of three tabs)

Scroll down to 'Skills' box 

select Edit.

ALSO: At the top of the form is a "Add New Group" button. Us this to add new categories.



Once you've created the new groups, you'll have to add them to the search form:

## Editing the Form

SideBarMenu -> My SItes -> NAIWE

SideBarMenu -> Users -> Profile Search

Click "Profile Search" to Edit it

Click "Add Field" to add the new Categories

> April: Also, I am thinking it would be more useful to not include company name, country, and zip code, and to add state options with one additional option for non-US. How do I do this?

You'd use the same procedure as above: Edit/Add new fields in the Profile Fields page. Then edit the Form to show them.

naiwe help

Administratively, correcting this requires admin to begin from the my sites pull down menu and selecting network admin and users bringing you the users page. Staying on the left side menu bar, select profile fields under users. Once the profile fields page loads, select the professional tab (center of three tabs), and then scroll down until you see the experience box with associated labels. At the bottom of this box, select edit.

## Developers Notes

instructions:
https://dontdream.it/bp-profile-search/form-templates/ 

Modified `./themes/naiwe/buddypress/members/bps-form-naiwe.php` - our custom form template
Modified `./plugins/buddypress/bp-templates/bp-legacy/css/buddypress.min.css` - added styling to handle 3 columns

