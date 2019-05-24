# BASH Second Year Assignment
This repository contains three Shell scripts as part of the second year, second semester Operating Systems module assignment. 
The user guides of all three scripts are displayed below.

***

## Area.bash

***
After the user starts the program, the program immediately welcomes the user and displays the options, these are, to calculate an area or exit. <br>
The first option prompts the user for input of width and height. 
Exit, terminates the script. <br>
The user must enter either a decimal number or an integer. (e.g. 34, or 34.5). Letters, symbols or pressing Enter without input, is not allowed. <br>
The program will not restrict the user on the length of the number.
After the width is correct, the program asks for height.
When the user inputs it, then the program displays the result in square inches and square meters. 
<br>

## Sales.bash

***

As a prerequisite, the file named “records.txt” must be in the same directory that the script is in, in order to retrieve existing records. If it’s not there, then when the user tries to save new records, a new file will be created.
The user can:<br>
<br>
* Add a record that is saved temporarily to the memory
* Add multiple records that are saved temporarily to memory
* Display and sort the records (by sales amount or by name) that are kept in the memory
* Save the records from memory to the file
* Display and sort the records (by sales amount or by name) from the file
* Count all records in the file.
<br>
There are numbered menus that the user can navigate by typing the corresponding number for the functionality he wants. 
The records inserted to the program, are saved only temporarily to the memory unless they are saved to the file (records.txt).
<br><br>
If the user selects to insert a new record, the system asks for a name, and requires it to be with its first letter capital. It also asks for the Quarterly Sales of the Salesman, and accepts floating and long integers. Once the user’s data is validated and inserted, a message is shown about the bonus of the newly inserted employee and the program still does not terminate. 
<br><br>
If the user requests to insert multiple records to the file, the program asks first for the number of records that the user wants to insert. Then the user can insert the users one by one as if he would do if he was inserting one. 
In case of Exit, the program terminates.
<br>

## Manage.bash

***
<p>The user is prompted to select between the two main menus: the user management or the file archiver.&nbsp;</p>
<p>Selecting the user/group management, prompts the user to select which functionality he wants to initiate. The functionalities of this part of the program are described below.</p>
<p></p>
<ol>
<li style="text-indent: -.25in;">Add new Group &ndash; Asks for a group name and inserts the group if there is no other group with the same name, forbids the insertion and prompts the user again if there is.</li>
<li style="text-indent: -.25in;">Add new User &ndash; Adds a new user in the system if there is no user with the same name.</li>
<li style="text-indent: -.25in;">Delete Group &ndash; Deletes the specified group if it exists.</li>
<li style="text-indent: -.25in;">Delete User &ndash; Deletes the specified User if exists. Cannot delete the primary group.</li>
<li style="text-indent: -.25in;">Edit Group &ndash; Provides options for editing a group. They are displayed below.
<ol>
<li style="margin-left: 1.0in; text-indent: -.25in;">Edit group name &ndash; Edits a group&rsquo;s name</li>
<li style="margin-left: 1.0in; text-indent: -.25in;">Insert User to group &ndash; Inserts a user to the specified group</li>
<li style="margin-left: 1.0in; text-indent: -.25in;">Remove user from group</li>
<li style="margin-left: 1.0in; text-indent: -.25in;">Back</li>
<li style="margin-left: 1.0in; text-indent: -.25in;">Exit</li>
</ol>
</li>
<li style="text-indent: -.25in;">Edit User
<ol>
<li style="margin-left: 1.0in; text-indent: -.25in;">Edit name &ndash; Change the name of a user</li>
<li style="margin-left: 1.0in; text-indent: -.25in;">Edit password &ndash; Change the password of a user</li>
<li style="margin-left: 1.0in; text-indent: -.25in;">Back</li>
<li style="margin-left: 1.0in; text-indent: -.25in;">Exit</li>
</ol>
</li>
<li style="text-indent: -.25in;">Back</li>
<li style="text-indent: -.25in;">Exit</li>
</ol>
<p></p>
<p>Selecting the Archive Directory menu, prompts to a different menu. Instructions are given to the user as to what he must have prepared in order to proceed. The instructions are displayed below:</p>