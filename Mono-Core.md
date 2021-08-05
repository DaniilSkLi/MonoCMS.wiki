**MonoCMS** has a so-called **core** in it.  
This is a rather important element of the entire CMS, it is he who makes it easy to write a plugin, connect to the database, and almost everything.  
This core was made as independent as possible, so you can simply copy it and use it in your project without MonoCMS.

### Details  
The kernel has several main files:
* `core.php` is the main include file that includes all core components.
* `settings.ini` - settings for connecting and running the kernel.
* `Data/connect.ini` - data about the database.
* `init.php` is a file that initializes the kernel components.

You can easily, if you need to expand its functionality, simply by writing and copying the necessary php files into the core.
`core.php` will automatically connect them even from under the folders. 