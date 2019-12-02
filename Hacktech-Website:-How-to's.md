Welcome to the hacktechpy.io!

The server is being served from /home/hacktech/hacktechpy.io/. To update the live website, make changes from your local machines, and just do git pull from that above folder. 

At this point, you should have gotten the key pair from the previous webmaster. If not, contact me at moziyan414@gmail.com

The following is a list of things that should be done each year before applications open. 

* Early December -- go into /home/hacktech/hacktechpy.io/hacktech/modules/applications/resumes
    * `rm *`

* Early December -- go into /home/hacktech/hacktechpy.io/hacktech/cur_year.py and change the year. 

* Early December -- go into the database with `mysql -u hacktech -p hacktech2020 < sql/yearly_script.sql`. Enter in the email password. This will remove all applications from the DB so we can fill it with newer ones this year. 

* To close the applications, go into `/home/hacktech/hacktechpy.io/hacktech/modules/applications/routes.py`, 
and comment out everything in the dashed lines. 




