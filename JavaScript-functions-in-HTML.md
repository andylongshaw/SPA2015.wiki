[Home] (Home)

## Triggering JavaScript from HTML
Most client-side functionality in Web applications is based on JavaScript running in the browser. You can get the browser to trigger your JavaScript in various ways. Once of the most common ways is to call it from an **onclick** event handler on an HTML form as shown below:

    <input type="button" onclick="javascript:alert(this.form.username.value + ' ' +
                                          this.form.password.value);" value="Submit">

This example shows how you could call the JavaScript **alert* function which displays its parameter to the user in a messagebox.

## JavaScript in the browser
To perform more complex tasks you can define a JavaScript function in a **script** element:

    <script>
      function saveUserData(theForm) {
        alert(theForm.username.value + ' ' + theForm.password.value);
      };
    </script>

## POSTing to a server in JavaScript
The simplest and most transparent way to post data back to a server in JavaScript is to use the **XMLHttpRequest** object.

For example, if we wanted to send the username and password entered by the user back to the server, we could create the message:

    var userinfo = "username=" + theForm.username.value + 
                                          "&password=" + theForm.password.value;

Then create an instance of **XMLHttpRequest**:

    var req = new XMLHttpRequest(); 

Then define the type of request we want (POST) and the content type (application/x-www-form-urlencoded) using the **open** and **setRequestHeader** methods respectively: 
		
    req.open("post", 
             "http://192.168.0.45/mutillidae/index.php?page=capture-data.php", 
             true);
    req.setRequestHeader("Content-Type", "application/x-www-form-urlencoded"); 

Finally, you can send your message to the server:

    req.send(userinfo);		

## Event handling
When you send information to a remote location, you may want to do other actions when the request has completed. The **XMLHttpRequest** maintains a [readyState property] (http://www.w3schools.com/ajax/ajax_xmlhttprequest_onreadystatechange.asp) which will be set to **4** when the call has completed. You can hook up an event handler to monitor changes to this property by assigning a JavaScript function to the **onreadystatechange** function of the **XMLHttpRequest**.

For example, if our script was triggered from a **form** in a **div** and we wanted to hide the **div** when the request has completed, we could write a function like this:

    req.onreadystatechange = function() { 
      if (req.readyState == 4) { 
        theForm.parentNode.style.display="none";
      }
    };

Quite often these days people will use JavaScript libraries like JQuery to do most of the grunt work for the transmission, encoding and error handling, but all this is essentially doing is wrapping the XMLHttpRequest for you.

## Error handling
Since the XMLHttpRequest can generate exceptions if the call fails you should surround it with a try/catch block to catch the exception and inform the user of the error:

    try { 
      ...
    } catch(e) { 
      alert(e.message);
    };

## References
* W3 Schools [JavaScript Tutorial] (http://www.w3schools.com/js/default.asp)