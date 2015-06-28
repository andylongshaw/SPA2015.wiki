[Home] (Home)

HTML syntax recap for forms etc including entities for special characters

## Defining a form
You can define a form containing fields, buttons, etc.

For example:

    <form>
      <table>
        <tr><td>Username</td><td><input name="username" type="text"></td></tr>
        <tr><td>Password</td><td><input name="password" type="password"></td></tr>
        <tr><td colspan="2"><input type="button" value="Submit"></td></tr>
      </table>
    </form>

In this example, a table is used to position the fields and the submit button.

Other things to note:

* The **input** element specifies a form field. 
* A field can be named to allow it to be accessed from javascript using the **name** attribute.
* The **type** of a field indicates whether it is a text entry field (**text**), obscured text entry field (**password**) or a button (**button**)
* The **button** field with a **value** for **Submit** indicates the button that submits the form back to the server.

The form is submitted back to the server using HTTP POST with the fields as name/value pairs in the POST body. 

## Defining a table
Use the **table** element to define a table, define rows using **tr** and define columns within a row using **td**.

To make a field span multiple columns, use the **colspan** attribute:

        <tr><td colspan="2"><input type="button" value="Submit"></td></tr>

## Using a div
You can use a **div** element to separate different parts of your HTML:

    <div id="revalidate" ...>
      ...
    </div>

You can use CSS to control where the contents of the **div** by adding a style attribute to the **div**, for example:

    style="padding:20px; background-color:#ccccff; ..."

You can separate different aspects of style using semi-colons as above.

Things you might want to do:

* position: absolute - absolute position on screen
* top: 250px - number of pixels from the top of the screen
* left: 400px - number of pixels from the left of the screen
* background-color:#ccccff - background colour in [hex format] (http://www.w3schools.com/cssref/css_colors.asp)
* border: solid black 1px - colour, size and style of border
* border-radius :15px - rounded border control

## Reference
* W3 Schools [HTML reference] (http://www.w3schools.com/html/default.asp)
* W3 Schools [CSS reference] (http://www.w3schools.com/css/default.asp)