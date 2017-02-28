### Usage
Disclaimer: IrIs is a work in progress. In fact, it may not work at all.

```
IrIs(input, output, button);
```
You must specify the target places for the input and output of IrIs. Example:
```
var input = document.getElementById("input");
var output = document.getElementById("output");
var button = document.getElementById("button");
IrIs(input, output, button);
```
In this, you specify the targets and store them in a variable, then call the function. The button is also stored in a variable. This is how IrIs knows if the ```submit``` button is pressed. It is supposed to read the data written by the user in the input, then outputs in the specified output box. To be specific, it makes the element via the ```convElem()``` function, then writes it to the ``` output ```.

Since this is a JavaScript API, you can style it to your specifications. In your ```main.css``` file, you have to make a class for ```.conversation-pieceIrIs``` and style that. You will also have to style the input ```.conversation-pieceself```.

<h3>Examples

```
<!DOCTYPE html>
<html>
  <head>
    <script src="/from/to/IrIs.js"></script>

  </head>
  <body>
    <div id="yourid"></div>
    <input placeholder="yourplaceholder" id="yourid"/>   
  </body>
</html>
```

Another feature is the JSON. At the end of the `while` loop, there is a `parseJSON.push()` command, which pushes a JSON object 
