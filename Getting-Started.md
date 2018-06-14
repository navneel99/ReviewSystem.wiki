## Installation
First clone the repository using ```git clone```. Then run by any of the methods.

### Using Anaconda :
```
$ conda create -n rvs python=3
$ source activate rvs
$ pip install -r requirements.txt
```
### Using Virtualenv : 
Open the ReviewSystem-master folder then type:
```
$ virtualenv ReviewSystem
$ . ReviewSystem/bin/activate
$ pip install -r requirements.txt
$ touch review_project/ratings/migrations/__init__.py
```
### Other Methods:
If you are using any other methods than the above two, then manually install the software given in requirements.txt<br>
Now create a folder named <i>migrations</i> in the folder <i>ratings</i>. <br>Make an empty python file inside and name it as <i>\_\_init\_\_.py</i>.<br><b>Do note that there are double underscores on each side of 'init'</b> 
 a folder 'migrations' is created in the app 'ratings' and an empty file 'init.py' is added.





## Running the app locally

After successfully installing the app, running the app locally requires the user to migrate changes and create databases. Open the review_system folder and type in the following:

```
$ python manage.py makemigrations
$ python manage.py migrate
$ python manage.py runserver
```

For subsequent executions, just write:
```
$python manage.py runserver
```
<!--Enter image of running server here-->
