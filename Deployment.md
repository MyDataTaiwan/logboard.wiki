1. Update the latest code on the cloud instance.
1. Comment out `path('dashboard/',...)` in `mylog14Dashboard/urls/py` ([issue #4](https://github.com/MyDataTaiwan/mylog14-dashboard/issues/4)).
1. Re-create database

    ```bash
    $ python3 manage.py makemigrations
    $ python3 manage.py migrate
    ```

1. Uncomment `path('dashboard/',...)`
1. You should be able to access the dashboard URL now.

# Update Dependencies

Backend is using Gunicorn in a virtual environment. You can follow the steps to update the Python dependencies:

```
$ cd mylog14-dashboard/
$ source venv/bin/activate
(venv) $ python3 -m pip install -r requirements.txt
(venv) $ deactivate
$ sudo service supervisor restart
```