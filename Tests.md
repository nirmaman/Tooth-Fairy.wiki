<table>
<tr>
<th align="center">Test ID</th>
<th>Test description</th>
<th>Pre Condition</th>
<th>Test Steps</th>
<th align="center">Test Data (inputs)</th>
<th>Expected Results</th>
<th>Actual results</th>
<th>Pass / Fail</th>
</tr>
<tr>
<td align="center">1</td>
<td>Register – approve a new user by the admin.</td>
<td>The user needs to register to the website.</td>
<td>Make a request to register and enter to the admin section to approve it.</td>
<td align="center">User Email: <a href="mailto:aaa@gmail.com">aaa@gmail.com</a> User Password : 123456789</td>
<td>The new user will be added to the database.</td>
<td>The new user added to the database.</td>
<td>Pass</td>
</tr>
<tr>
<td align="center">2</td>
<td>Login – an exist user succeed to login to the website.</td>
<td>The user needs to register to the website.</td>
<td>In the login page, enter email and password of a registered user.</td>
<td align="center">User Email: <a href="mailto:aaa@gmail.com">aaa@gmail.com</a> User Password : 123456789</td>
<td>The user will pass to the page of booking.</td>
<td>The user passes to the page of booking.</td>
<td>Pass</td>
</tr>
<tr>
<td align="center">3</td>
<td>Login - an admin can enter to the page of admin</td>
<td>The admin needs to be considered as an admin.</td>
<td>In the login page, enter email and password of an admin.</td>
<td align="center">Admin Email: <a href="mailto: my.tooth.fairy0@gmail.com"> my.tooth.fairy0@gmail.com</a> Admin Password: ***** </td>
<td>The admin will pass to the page of managment panel.</td>
<td>Once the admin connect to the website, he transfered to the managment panel.</td>
<td>Pass</td>
</tr>
<tr>
<td align="center">4</td>
<td>Login – verify the messages for invalid login.</td>
<td>The user is registered to the website.</td>
<td>Enter a password or an email that aren’t correct.</td>
<td align="center">Email or password of user that doesn’t exist in the system.</td>
<td>A message that says “incorrect input” will be shown on the screen.</td>
<td>A message that says “incorrect input” is shown on the screen.</td>
<td>Pass</td>
</tr>
<tr>
<td align="center">5</td>
<td>Register – verify the messages for an existing user.</td>
<td>The user is registered to the website.</td>
<td>Enter a password and an email of a user that is already exist.</td>
<td align="center">User Email: <a href="mailto:aaa@gmail.com">aaa@gmail.com</a> User Password : 123456789</td>
<td>A message that says “User already exists” will be shown on the screen.</td>
<td>A message that says “User already exists” is shown on the screen.</td>
<td>Pass</td>
</tr>
<tr>
<td align="center">6</td>
<td>Login – verify the messages for unexisting user.</td>
<td>The user doesnt register to the website.</td>
<td>Enter a password and an email of a user that doesnt exist.</td>
<td align="center">User Email: <a href="mailto:bbb@gmail.com">bbb@gmail.com</a> User Password : 123456789</td>
<td>A message that says “User doesnt exist” will be shown on the screen.</td>
<td>A message that says “User doesnt exist” is shown on the screen.</td>
<td>Pass</td>
</tr>
<tr>
<td align="center">7</td>
<td>Navigator bar - all the buttons work in the navigation bar in the website.</td>
<td>None.</td>
<td>The client need to press on buttons in the navigation bar.</td>
<td align="center">None.</td>
<td>Each button of the navigation bar will transfer the client to the right location in the website.</td>
<td>Each button of the navigation bar transfer the client to the right location in the website.</td>
<td>Pass</td>
</tr>
<tr>
<td align="center">8</td>
<td>Personal stories - check if the button changes slide to the next story.</td>
<td>React-app / JavaScript must be running.</td>
<td>The client is in slide show location.</td>
<td align="center">None.</td>
<td>The stories will be changed each press to the next story.</td>
<td>The stories are changing each press to the next story.</td>
<td>Pass</td>
</tr>
<tr>
<td align="center">9</td>
<td>Video - the video is shown when the button "play" is pressed.</td>
<td>React-app / JavaScript must be running.</td>
<td>The client press on the button "play".</td>
<td align="center">None.</td>
<td>The video will be displayed.</td>
<td>The video is displaying.</td>
<td>Pass</td>
</tr>
<tr>
<td align="center">10</td>
<td>Booking - request to book an appointment.</td>
<td>The user must be registered to the website.</td>
<td>The user login to the website and fill in all the inputs feilds that are in the request to book an appointment form. Then the user press "Submit"</td>
<td align="center">User Email: <a href="mailto:aaa@gmail.com">aaa@gmail.com</a> User Password : 123456789</td>
<td>A message that says "Your request sent to the admin" will be shown on the screen.</td>
<td>Once the user filled the form and pressed "send", a message that says "Your request sent has been received by the system" is shown on the screen.</td>
<td>Pass</td>
</tr>
</table>