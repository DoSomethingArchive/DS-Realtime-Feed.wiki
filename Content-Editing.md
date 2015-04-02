To help reduce application complexity and due to the fact content editing required for the Realtime feed is relatively simple, this application uses Github as it's content management system. 

# Adding a user 
Please have them create a Github account and add them to the Editors team https://github.com/orgs/DoSomething/teams/editors

This will give them write access, so please make sure they use caution! 

# Editing content
1. Head over to the following URL, https://github.com/DoSomething/DS-Realtime-Feed/tree/dev/public/data
2. Click the file you're trying to edit (the name should indicate it).
3. Click on the edit button at the top, 

![Button to click](http://i.imgur.com/uUxGEJQ.png)

You're now in essentially a web based notepad, works like any text editor. Some general rules to follow, for specific guides look at the section below.

* Every line has two key parts, separated by a colon. The left side is the name of what you're changing, the right side is the actual value you want. For example,

`"title": "Abdul, 18",`

In this case were editing a title and the value we want to display is Abdul, 18. 

* Never change the left side of the line (Eg: "title" above). You should only have to touch the right side. 

* Don't remove the quotation marks around everything! For technical reasons this needs to be here, but don't worry, the text displayed won't actually show them. 

When you're done editing, fill in the details at the bottom and hit that green button! A developer will review it (to make sure the file is formatted correctly from a technical point of view) and deploy it to the site! 

![How to save your changes](http://i.imgur.com/1Dt9Wkg.png)

## Editing Featured Members
Open featured_members.json in the URL provided at the top of the page. The following image illustrates what each value refers to. 

![Value references](http://i.imgur.com/RgVPaki.png)