## Step 1: Import Tooltip Javascript  

if you are using the GUI for a Fandom wiki, then you would only have to do a simple step.  
Go to the wiki page called **MediaWiki:ImportJS** and put in the following code:  
`dev:Tooltips.js`

If you are using the GUI for your own MediaWiki wiki, you would have to manually grab the code from the Fandom Developers page for the tooltips.js, and create a .js and .css page to import the tooltips code  
**JS:** [https://dev.fandom.com/wiki/MediaWiki:Tooltips.js](https://dev.fandom.com/wiki/MediaWiki:Tooltips.js)  
**CSS:** [https://dev.fandom.com/wiki/MediaWiki:Tooltips.css](https://dev.fandom.com/wiki/MediaWiki:Tooltips.css)  

## Step 2: Import CSS

Copy the code from [Common.css](https://github.com/TripleLuxen/Recipe-GUI-for-Minecraft-server-wikis/blob/main/Common.css) and either put it in the page **MediaWiki:Common.css** or in a custom CSS page

## Step 3: Import Javascript

Copy the code from [common.js](https://github.com/TripleLuxen/Recipe-GUI-for-Minecraft-server-wikis/blob/main/common.js)  and either put it in the page **MediaWiki:Common.js** or in a custom js page

## Step 4: Upload images

Upload the images from the [Images](https://github.com/TripleLuxen/Recipe-GUI-for-Minecraft-server-wikis/tree/main/Images) Folder into your wiki

## Step 5: Create Lua Modules

You must create a Module for **every Lua file** in this repository on your wiki and call it "Module:" and the name of the file without the ".lua".
For example [Crafting.lua](https://github.com/TripleLuxen/Recipe-GUI-for-Minecraft-server-wikis/blob/main/Crafting.lua) would be put into a module called Module:Crafting

_Note: Any typos and differences in letter cases (Uppercase and lowercase) in the names will make the GUI not work._

## Step 6: Create Templates

You must create a Template for **every file in the  [Templates](https://github.com/TripleLuxen/Recipe-GUI-for-Minecraft-server-wikis/tree/main/Templates)** Folder on your wiki and call it "Template:" and the name of the file.
For Example: [Crafting Table](https://github.com/TripleLuxen/Recipe-GUI-for-Minecraft-server-wikis/blob/0f1f1839a17f40b5a0a6bab060380660e9ed0d54/Templates/Crafting%20Table) would be put into a Template Page called Template:Crafting Table
  
  
Now you're all set! read the [User Manual](https://github.com/TripleLuxen/Recipe-GUI-for-Minecraft-server-wikis/wiki/User-Manual) for information on using the GUI.

