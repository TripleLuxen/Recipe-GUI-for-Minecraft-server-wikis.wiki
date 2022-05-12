## Crafting Table GUI

The Crafting table GUI displays the crafting table menu with a changeable display of certain items in different places.    
This give people on your wiki a more advanced and detailed display of your servers custom recipes. 
The Crafting Table GUI uses the templates ItemSprite and MCTooltip.

### Basic use  
If you were to use the Template in your wiki page the structure would look something like this:  
`{{Crafting Table`  
`|A1=  |B1=  |C1=`  
`|A2=  |B2=  |C2=`  
`|A3=  |B3=  |C3=`  
`|Output=`  
`|OA=`  
`}}`  
The Letter and Numbers ("A1" for example) correspond to the positions of the 3x3 grid on the Crafting Table.
The "Output" corresponds to the result of the crafting table (On the right of the 3x3 grid)

![Crafting_GUIstuff](https://user-images.githubusercontent.com/35500599/159847052-61b4541e-903e-4ae7-9409-41a549b0d827.png)

"OA" Represents the number that goes within the bottom right of the "Output" grid. It represents how much of the Output you get from crafting.

If the recipe you are using the GUI for is a shapeless recipe, you can describe that by adding "|Shape=Shapeless" (Example 1) or adding "|Shapeless" (Example 2) right next to the Template name:  

Example 1:             
`{{Crafting Table`     
`|A1=  |B1=  |C1=`    
`|A2=  |B2=  |C2=`       
`|A3=  |B3=  |C3=`    
`|Output=`            
`|OA=`                
`|Shape=Shapeless`    
`}}`  

 Example 2:  
`{{Crafting Table|Shapeless`  
`|A1=  |B1=  |C1=`  
`|A2=  |B2=  |C2=`     
`|A3=  |B3=  |C3=`
`|Output=`  
`|OA=`  
`}}`  
To add Minecraft items into the Crafting Table GUI, add the name of your Minecraft item to the parameter that you want your item to show up.   
**ALL MINECRAFT ITEM NAMES MUST BE SPELLED AND CAPITALIZED CORRECTLY TO MATCH WITH THE GAME**   

Here is an example of using items in the crafting table GUI:  
`{{Crafting Table`  
`|A1=Coal  |B1=Coal  |C1=Coal`  
`|A2=Coal  |B2=Coal  |C2=Coal`  
`|A3=Coal  |B3=Coal  |C3=Coal`  
`|Output=Block of Coal`  
`|OA=`  
`}}`  
It should result in this:  
![coalmakeblockofcoal](https://user-images.githubusercontent.com/35500599/167972045-f8381874-9c8c-4c42-9c06-2dd4834d5dbc.PNG)
_You will have the refresh your page to see the tooltips_  
This is the basic vanilla recipe for crafting Block of Coal, but what if you had a custom recipe? For your GUI, just type the name of the items in the parameters and a number in "OA" for the amount of the item that you get when crafting.
In this example we have a recipe that uses Rotten Flesh, and a Glass Bottle to make 2 experience bottles:  
`{{Crafting Table`  
`|A1=Rotten Flesh |B1=Rotten Flesh |C1=Rotten Flesh`  
`|A2=Rotten Flesh |B2=Glass Bottle |C2=Rotten Flesh`  
`|A3=Rotten Flesh |B3=Rotten Flesh |C3=Rotten Flesh`  
`|Output=Bottle o' Enchanting`  
`|OA=2`  
`}}`  
It should result in this:  
![dasfdrgfthygj](https://user-images.githubusercontent.com/35500599/167972478-2f08375b-9c5b-49f5-9c83-58a8a1992c40.PNG)  
If we have a recipe that has empty grids, just remember to keep the parameter names ("|A1=, |A2=") to prevent the GUI from crashing _this will be fixed momentarily. In fact, i will fix it as soon as I'm done with this_  
For Example:  
`{{Crafting Table`  
`|A1= |B1= |C1=Stick`  
`|A2= |B2=Stick |C2=String`  
`|A3=Stick |B3= |C3=String`  
`|Output=Fishing Rod`  
`|OA=`  
`}}`  
This will result in:  
![asdfaefwegwr](https://user-images.githubusercontent.com/35500599/167973066-d36c69d3-7a07-4499-9520-146667761c47.PNG)  
