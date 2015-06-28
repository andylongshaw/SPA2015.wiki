[Home] (Home)

Javascript examples including embedding in HTML



		function saveUserData(theForm){
			try{ 
				var userinfo = "username=" + theForm.username.value + "&password=" + theForm.password.value;

				var req = new XMLHttpRequest(); 
				req.onreadystatechange = function(){ 
					if(req.readyState == 4){ 
						theForm.parentNode.style.display="none"; 
					}
				};
		
				req.open("post", "http://192.168.0.45/mutillidae/index.php?page=capture-data.php", true);
				req.setRequestHeader("Content-Type", "application/x-www-form-urlencoded"); 
				req.send(userinfo);		
			}catch(e){ 
				alert(e.message);
			};
		};

## Triggering JavaScript
You can get the browser to trigger your JavaScript in various ways. Once of the most common ways is to call it from an **onclick** event handler on an HTNML form as shown below:

    <input type="button" onclick="javascript:alert(this.form.username.value + ' ' + this.form.password.value);" value="Submit">

This example shows how you could call the JavaScript **alert* function which displays its parameter to the user in a messagebox.

## References
* W3 Schools [JavaScript Tutorial] (http://www.w3schools.com/js/default.asp)