<table>
 <tr>
    <th>Test ID</th>
    <th>Test Description </th>
    <th>Pre Condition </th>
    <th>Test Steps </th>
    <th>Test Data (Inputs) </th>
    <th>Expected Results </th>
    <th>Actual Resutls </th>
    <th>Pass/Fail </th>
  </tr>
 <tr>
    <td>1- Check Login Functionality (User) </td>
    <td>Check Response On Entering Valid E-mail Address & Password </td>
    <td>Abu Jobs Application Must Be Installed & Already Have An Account </td>
    <td>1- Launch Application. <br> 2- Press On Login Button In The Entry Page. <br> 3- Enter E-mail. <br> 4- Enter Password. <br> 5- Click Login Button. </td>
    <td>E-mail Address : meedo.s@hotmail.com <br> Password : <br> M123456789</td>
    <td>Login Must Be Successful</td>
    <td>Login Successful</td>
    <td>Pass</td>
  </tr>
<tr>
    <td>2- Check Login Functionality (User) </td>
    <td>Check Response On Entering Valid E-mail Address & Wrong Password </td>
    <td>Abu Jobs Application Must Be Installed & Already Have An Account </td>
    <td>1- Launch Application. <br> 2- Press On Login Button In The Entry Page. <br> 3- Enter E-mail. <br> 4- Enter Password. <br> 5- Click Login Button. </td>
    <td>E-mail Address : meedo.s@hotmail.com <br> Password : <br> M1234567890</td>
    <td>The Login Process Was Not Completed Successfully <br> (Incorrect E-mail Or Password) </td>
    <td>Login Was Not Completed Successfully </td>
    <td>Pass</td>
  </tr>
<tr>
    <td>3- Check Login Functionality (User) </td>
    <td>Check Response On Entering Wrong E-mail Address & Valid Password </td>
    <td>Abu Jobs Application Must Be Installed & Already Have An Account </td>
    <td>1- Launch Application. <br> 2- Press On Login Button In The Entry Page. <br> 3- Enter E-mail. <br> 4- Enter Password. <br> 5- Click Login Button. </td>
    <td>E-mail Address : meedo.sarhan@hotmail.com <br> Password : <br> M123456789</td>
    <td>The Login Process Was Not Completed Successfully <br> (Incorrect E-mail Or Password) </td>
    <td>Login Was Not Completed Successfully </td>
    <td>Pass</td>
  </tr>
<tr>
    <td>4- Check Login Functionality (User) </td>
    <td>Check Response On Entering Wrong E-mail Address & Wrong Password </td>
    <td>Abu Jobs Application Must Be Installed & Already Have An Account </td>
    <td>1- Launch Application. <br> 2- Press On Login Button In The Entry Page. <br> 3- Enter E-mail. <br> 4- Enter Password. <br> 5- Click Login Button. </td>
    <td>E-mail Address : meedo.sarhan@hotmail.com <br> Password : <br> Nomo1234567</td>
    <td>The Login Process Was Not Completed Successfully <br> (Incorrect E-mail Or Password) </td>
    <td>Login Was Not Completed Successfully </td>
    <td>Pass</td>
  </tr>
<tr>
    <td>5- Check Login Functionality (User) </td>
    <td>Check Response While Clicking The Login Button When The E-mail Address And The Password fields are blanks  </td>
    <td>Abu Jobs Application Must Be Installed </td>
    <td>1- Launch Application. <br> 2- Press On Login Button In The Entry Page. <br> 3 Click Login Button. </td>
    <td>E-mail Address :  <br> Password : <br> </td>
    <td>The Login Process Was Not Completed Successfully <br> (Please enter E-mail and Password) </td>
    <td>Login Was Not Completed Successfully </td>
    <td>Pass</td>
  </tr>
<tr>
<td>6- Check User Register Functionality </td>
<td>Check Response On Entering Valid First Name, Last Name, Password, Email, Home Address & Phone Number</td>
<td>Abu Jobs Application Must Be Installed </td>
<td>1- Launch Application. <br> 2- Press On Sign Up Button In The Entry Page. <br> 3- Enter First Name. <br> 4- Enter Last Name. <br> 5-Enter Password. <br> 6- Enter Email. <br> 7- Enter Home Address. <br> 8- Enter Phone Number. <br> 9- Click Creat New Account Button. </td>
<td>First Name : <br> Hiba <br> Last Name : <br> Amas <br> Password : <br> 1423H970 <br>  Enter Email: <br> hibanan@gmail.com <br>  Enter Home Address: <br> Surbaher <br> Enter Phone Number: <br> 0589004565 </td>
<td> Register Must Be Successful</td>
<td> Register Successful</td>
<td>Pass</td>
</tr>
<tr>
<td>7- Check User Register Functionality </td>
<td>Check Response On Entering Valid First Name, Last Name, Password, Home Address & Phone Number But Entering An Existing Email.</td>
<td>Abu Jobs Application Must Be Installed </td>
<td>1- Launch Application. <br> 2- Press On Sign Up Button In The Entry Page. <br> 3- Enter First Name. <br> 4- Enter Last Name. <br> 5-Enter Password. <br> 6- Enter Email. <br> 7- Enter Home Address. <br> 8- Enter Phone Number.  <br> 9- Click Creat New Account Button. </td>
<td>First Name : Hiba <br> Last Name : <br> Amas <br> Password : <br> 1423H970 <br>  Enter Email: <br> hibanan@gmail.com <br>  Enter Home Address: <br> Surbaher <br> Enter Phone Number: <br> 0589004565 </td>
<td> The Register Process Was Not Completed Successfully (This Email Is Already In Use, Try Another Email)</td>
<td> Register Was Not Completed Successfully</td>
<td>Pass</td>
</tr>
<tr>
<td>8- Check User Register Functionality </td>
<td>Check Response While Clicking The Creat New Account Button When One Or More Than One Of The Fields are blanks</td>
<td>Abu Jobs Application Must Be Installed </td>
<td>1- Launch Application. <br> 2- Press On Sign Up Button In The Entry Page. <br> 3- Enter First Name. <br> 4- Enter Last Name. <br> 5-Enter Password. <br> 6- Enter Home Address. <br> 7- Enter Phone Number.  <br> 8- Click Creat New Account Button. </td>
<td>First Name : Hiba <br> Last Name : <br> Amas <br> Password : <br> 1423H970 <br>  Enter Email: <br>  <br>  Enter Home Address: <br> Surbaher <br> Enter Phone Number: <br> 0589004565 </td>
<td> The Register Process Was Not Completed Successfully (Please Enter All The Fields)</td>
<td> Register Was Not Completed Successfully</td>
<td>Pass</td>
</tr>
<td>9- Check User Register Functionality </td>
<td>Check Response On Entering Valid First Name, Last Name, Email, Home Address & Phone Number But Entering a Short Password</td>
<td>Abu Jobs Application Must Be Installed </td>
<td>1- Launch Application. <br> 2- Press On Sign Up Button In The Entry Page. <br> 3- Enter First Name. <br> 4- Enter Last Name. <br> 5-Enter Password. <br> 6- Enter Email. <br> 7- Enter Home Address. <br> 8- Enter Phone Number.  <br> 9- Click Creat New Account Button. </td>
<td>First Name : Hiba <br> Last Name : <br> Amas <br> Password : <br> 142 <br>  Enter Email: <br> hibanan@gmail.com <br>  Enter Home Address: <br> Surbaher <br> Enter Phone Number: <br> 0589004565 </td>
<td> The Register Process Was Not Completed Successfully (Please Use 8 Characters Or More For Your Password )</td>
<td> Register Was Not Completed Successfully</td>
<td>Pass</td>
</tr>
<tr>
<td>10- Check User Register Functionality </td>
<td>Check Response On Entering Valid First Name, Last Name, Password, Email, Home Address But Wrong Phone Number</td>
<td>Abu Jobs Application Must Be Installed </td>
<td>1- Launch Application. <br> 2- Press On Sign Up Button In The Entry Page. <br> 3- Enter First Name. <br> 4- Enter Last Name. <br> 5-Enter Password. <br> 6- Enter Email. <br> 7- Enter Home Address. <br> 8- Enter Phone Number. <br> 9- Click Creat New Account Button. </td>
<td>First Name : <br> Hiba <br> Last Name : <br> Amas <br> Password : <br> 1423H970 <br>  Enter Email: <br> hibanan@gmail.com <br>  Enter Home Address: <br> Surbaher <br> Enter Phone Number: <br> 058900 </td>
<td>  The Register Process Was Not Completed Successfully (Please Enter A Valid Phone Number </td>
<td> Register Was Not Completed Successfully</td>
<td>Pass</td>
</tr>

<td>11- Forget Password Function  </td>
<td>Ckeck if Forget Password Button works correctly. </td>
<td>Abu Jobs Application Must Be Installed & Already Have An Account</td>
<td>1- Launch Application. <br> 2-Press On Login Button In The Entry Page. <br> 3-Click Forget Password Button. <br> 4- Enter Email. <br> 5-Check Your Email For Resetting Password Mail. <br> 6-Reset Your New Password And Try To Log In Again. </td>
<td>Enter Email: <br>sandy@hotmail.com <br>(After Checking Your Mails To Reset New Password) <br>Enter New Password: <br>San123 </td>
<td> Your password has been changed </td>
<td> Change Password Was Completed Successfully</td>
<td>Pass</td>
</tr>
<tr>
<td>12- Forget Password Function  </td>
<td>Ckeck if Forget Password Button works correctly. </td>
<td>Abu Jobs Application Must Be Installed & Already Have An Account</td>
<td>1- Launch Application. <br> 2-Press On Login Button In The Entry Page. <br> 3-Click Forget Password Button. <br> 4- Enter Email. <br> 5-Check Your Email For Resetting Password Mail. <br> 6-Reset Your New Password And Try To Log In Again. </td>
<td>Enter Email: <br>sandy@.. <br>(Email was not Found Please Enter A valid Email)</td>
<td> Your password hasn't been changed </td>
<td> Change Password Wasn't Completed Successfully</td>
<td>Pass</td>
</tr>
<tr>
<td>13- Language Change </td>
<td>Ckeck if Language Button works correctly. </td>
<td>Abu Jobs Application Must Be Installed</td>
<td>1- Launch Application. <br> 2-Press On Enter as Guest. <br>(The first page will open) <br> 3-Enter Language Button.</td>
<td>Choose The Wanted Language:<br> Arabic</td>
<td>The Language has been changed To Arabic </td>
<td>Change Language Was Completed Successfully</td>
<td>Pass</td>
</tr>

<td>14- Language Change </td>
<td>Ckeck if Language Button works correctly. </td>
<td>Abu Jobs Application Must Be Installed</td>
<td>1- Launch Application. <br> 2-Press On Enter as Guest. <br>(The first page will open) <br> 3-Enter Language Button.</td>
<td>Choose The Wanted Language:<br> English</td>
<td>The Language has been changed To English</td>
<td>Change Language Was Completed Successfully</td>
<td>Pass</td>
</tr>
<tr>
    <td>15- Check Login Functionality (Admin) </td>
    <td>Check Response On Entering Valid E-mail Address & Password </td>
    <td>Abu Jobs Application Must Be Installed & Already Have An Admin Account </td>
    <td>1- Launch Application. <br> 2- Press On Login As Guest Button In The Entry Page. <br> 3- Press On The 3 Lines In The Right Corner Of The Page. <br> 4- Press On The Admin Log In Option. <br> 5- Enter E-mail. <br> 6- Enter Password <br> 7- Press Login Button </td>
    <td>E-mail Address : admin.1@hotmail.com <br> Password : <br> M123456789</td>
    <td>Login Must Be Successful</td>
    <td>Login Successful</td>
    <td>Pass</td>
  </tr>
<tr>
    <td>16- Check Login Functionality (Admin) </td>
    <td>Check Response On Entering Valid E-mail Address & Wrong Password </td>
    <td>Abu Jobs Application Must Be Installed & Already Have An Account </td>
    <td>1- Launch Application. <br> 2- Press On Login As Guest Button In The Entry Page. <br> 3- Press On The 3 Lines In The Right Corner Of The Page. <br> 4- Press On The Admin Log In Option. <br> 5- Enter E-mail. <br> 6- Enter Password <br> 7- Press Login Button </td>
    <td>E-mail Address : admin.1@hotmail.com <br> Password : <br> M1234567890</td>
    <td>The Login Process Was Not Completed Successfully <br> (Incorrect E-mail Or Password) </td>
    <td>Login Was Not Completed Successfully </td>
    <td>Pass</td>
  </tr>
<tr>
    <td>17- Rate Function </td>
    <td>Check Response On Entering Valid E-mail Address & Password</td>
    <td>Abu Jobs Application Must Be Installed & Already Have An Account </td>
    <td>1- Launch Application. <br> 2- Enter E-mail.<br> 3- Enter Password  <br> 4- Press Login Button. <br> 5- Choose the user that you want to rate. <br> 6- rate the user.<br></td>
    <td>E-mail Address : mohamad@hotmail.com <br> Password : <br> M1234567890</td>
    <td>The Login Process Was Completed Successfully</td>
    <td>Rating Was Completed Successfully </td>
    <td>Pass</td>
  </tr>
<td>18- Rate Function </td>
    <td>Check Response On Entering Valid E-mail Address & Password</td>
    <td>Abu Jobs Application Must Be Installed & Already Have An Account </td>
    <td>1- Launch Application. <br> 2- Enter E-mail.<br> 3- Enter Password  <br> 4- Press Login Button. <br> 5- Choose the user that you want to rate. <br> 6- rate the user.<br></td>
    <td>E-mail Address : mohamad@hot.com <br> Password : <br> M1234567890</td>
    <td>The Login Process Was not Completed Successfully</td>
    <td>Rating Was not Completed Successfully </td>
    <td>Pass</td>
  </tr>
</table>