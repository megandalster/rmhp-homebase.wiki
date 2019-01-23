Homeroom is a web-based application that provides database and room scheduling support
for the Ronald McDonald Houses in Portland and Bangor, Maine.

Installation: Homeroom runs on an Apache/MySQL/PHP server.  To install it, 

1. Download the [Demo Version](https://drive.google.com/drive/folders/0B89idqv1KuSVRUJjQUUxREZvcWM?usp=sharing), which has 2 files: rmhb-homeroom.zip and homeroomdb.sql
1. create a MySQL database "homeroomdb" on your server's localhost with database, user, and password 
 = "homeroomdb"
1. Import the file "homeroomdb.sql" from your downloaded Demo Version into the 
database homeroomdb.
1. Uncompress the file "rmhb-homeroom.zip" into the root directory of your server's localhost.
1. Point your browser to the file rmhb-homeroom/index.php in the root directory.  You should see the Homeroom login screen.  
1. Login with Admin1234567890 (same password) to get full administrative access to Homeroom on your server.

Usage: Homeroom can run stand-alone on a LAMP server or it can be embedded inside an iframe
in a browser, which provides easy access for your users.  An example of such an embedding is
shown at https://npfi.org/homebase-demo/.

Credits: Homeroom was developed in 2011 and 2013 by Felix Emiliano, Luis Rojas, David Phipps, Ruben Martinez, Alex Lucyk, Jesus Navarro, and Allen Tucker.  Since then, it has been significantly upgraded 
and is currently maintained by NPFI (https://npfi.org).

License: GNU General Public License v3.0 (https://www.gnu.org/licenses/gpl.txt)

For more details on using Homeroom as a project in a CO-FOSS course, visit the project Wiki
 (https://github.com/megandalster/rmh-homeroomcivi/wiki/Project-Resources/).

For any questions, please contact [Allen Tucker](mailto:allen@npfi.org).
