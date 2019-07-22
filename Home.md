Welcome to the garden wiki!

First, add manage_externals as a subtree: 
* git clone https://github.com/llpcarson/garden 
* cd garden/ 
* git subtree add --squash --prefix manage_externals https://github.com/ESMCI/manage_externals master 
* git push origin master

Now, add a manage_externals config file, pointing to two constituent repositories, lettuce and tomato.

