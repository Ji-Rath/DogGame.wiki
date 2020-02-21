Creating a textbox will allow you to create a textbox with the specified text and portrait.

***

Begin by creating a blank array

### Example
```
Text = [

];
```

***

Next, fill in the array with the specified format for each interaction
### Format
```
["Enter Message Here", Sprite, SpriteIndex]
```
### Example
```
Text = [
    ["Yo Man hows it going?",sEnemyalert,0],
    ["Its going pretty sicko mode, how about you?",sDogpaddlerface,1],
    ["Meh",sEnemyalert,1],
    ["Ive had better days",sEnemyalert,2]
]
```

***

That is it. To execute the textbox, create a textbox using the 'scrCreateTextBox' script and insert the text array as one of the arguments

### Example
```
scrCreateTextBox(Text);
```