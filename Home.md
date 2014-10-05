When running djangocms -p . mysite you might want to note that the correct format for postgres is something like 

## URL schema
<table>
<thead valign="bottom"><tr>
<th>Engine</th>
<th>Django Backend</th>
<th>URL</th>
</tr></thead>
<tbody valign="top">
<tr>
<td>PostgreSQL</td>
<td><tt>django.db.backends.postgresql_psycopg2</tt></td>
<td><tt>postgres://USER:PASSWORD@HOST:PORT/NAME</tt></td>
</tr>
<tr>
<td>PostGIS</td>
<td><tt>django.contrib.gis.db.backends.postgis</tt></td>
<td><tt>postgis://USER:PASSWORD@HOST:PORT/NAME</tt></td>
</tr>
<tr>
<td>MySQL</td>
<td><tt>django.db.backends.mysql</tt></td>
<td><tt>mysql://USER:PASSWORD@HOST:PORT/NAME</tt></td>
</tr>
<tr>
<td>MySQL (GIS)</td>
<td><tt>django.contrib.gis.db.backends.mysql</tt></td>
<td><tt>mysqlgis://USER:PASSWORD@HOST:PORT/NAME</tt></td>
</tr>
<tr>
<td>SQLite</td>
<td><tt>django.db.backends.sqlite3</tt></td>
<td>
<tt>sqlite:///PATH</tt> <a href="#id2">[1]</a>
</td>
</tr>
</tbody>
</table>


It might also be helpful to know that the irc channel on Freenode for #django-cms is a graveyard and your cries for help will go unanswered. 

However #django is more than happy to laugh at you for not writing your own CMS and will offer no help if you mention you are using djangoCMS. 

## Cooltip! 
Pillow will never work with pip and will require hours of googling. But just in case you haven't had enough fun yet smashing your head into the wall here is a little code snippet for Ubuntu

`sudo pip uninstall pillow`

`sudo apt-get install build-dep python-imaging`

`sudo apt-get build-dep python-imaging`

`sudo ln -s /usr/lib/`uname -i`-linux-gnu/libfreetype.so /usr/lib/`

`sudo ln -s /usr/lib/`uname -i`-linux-gnu/libjpeg.so /usr/lib/`

`sudo ln -s /usr/lib/`uname -i`-linux-gnu/libz.so /usr/lib/`

`sudo pip install Pillow`

I included sudo and assumed you aren't using virtualenv and would like to install system wide! The most likely scenario for this is that you are running a standard Ubuntu/Django image from Digital Ocean and would like to see how hard you can fuck yourself exactly. 

Also integrating your existing-working-for-months-never-crashed before project is easier than ever!
* Step 1. Remove your whole fucking application
* Step 2. Install DjangoCMS 
* Step 37. Re-integrate your apps into the project!

You might want to follow this quick tutorial if you have spent all day bringing your companies website down in effort to integrate DjangoCMS into and existing project!

Also fuck your views! Register your templates like a crazy person in DjangoCMS. 
Did you have a working contact form? Was it a simple view with crispy_forms and required no models? Well kiss it goodbye! DjangoCMS has streamlined the workflow to make sure you are surely fucking yourself as hard as you can. I mean why would the company give up all its secrets about all its mysterious bugs when it could just charge you money to help support your site? That's crazy! 