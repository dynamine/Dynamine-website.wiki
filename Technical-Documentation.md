# Welcome to the Dynamine-website wiki!

### Here we will outline how this repository is structured to enable you to begin contributing to this open-source project.

### The program is split up into 3 parts and are as follows:

1.) Dynamine-core: The windows service that manages the GPU miners

2.) Dynamine-UI: The User Interface, allowing the user to control how the miner is running

3.) Dynamine-Website: The portal for use of our platform, containing documentation, downloads, and contact information

### Within the Dynamine website repository there are a few things to note:

1.) Most all HTML pages are built off of base.html within the the templates folder. To use this base the file just needs to be within the templates folder, and have the following at the top of the file:

`{% extends 'base.html' %}`

`{% block content %}`

and the following at the end:

`{% endblock %}`

2.) When creating a new page, it is important to add it to the urls.py and views.py. These are both in the info_site folder and you can use other pages above as templates to add your new page to the file.

3.) All of our media files used in our pages are in info_site/static/info_site

### To run the website locally for testing you will need to do the following:
First you must ensure you have access to a mongodb instance.

1.) Ensure python is installed

`choco install python3`

`refreshenv`

2.) Install other requirements

`pip install -r requirements.txt`

3.) Run the server

`python manage.py runserver`

4.) Anytime you need to update the schema, run the following:

`python manager.py migrate`