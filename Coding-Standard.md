## Coding Standard for Bootstrap CSS
### Grammar
* Each statement brace adds a gap in front of the block for readability. 
* The selector is grouped separately on a line selector.
* Each statement should be on its own line to provide more accurate error reporting. 
* #fff is an example of a hexadecimal value that should be all lowercase. Lowercase characters are easier to recognize when scanning a page since their form is more immediately distinct.
* Each statement is the statement : after should insert a space.
* 0 units to the specified value to avoid, for example, with a margin: 0; instead of margin: 0px;


**Example-**

/* Bad CSS */

.selector, .selector-secondary, .selector[type=text] 

{

  padding:10px;

  margin:0px 0px 10px;

  box-shadow:0px 1px 2px #CCC,inset 0 1px 0 #FFFFFF

}

/* Good CSS */

.selector,.selector-secondary,.selector[type="text"]

{

  padding: 15px;

  margin-bottom: 15px;

  box-shadow: 0 1px 2px #ccc, inset 0 1px 0 #fff;

}

