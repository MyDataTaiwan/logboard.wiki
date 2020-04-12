1. Update the latest code on the cloud instance.
1. Comment out `path('dashboard/',...)` in `mylog14Dashboard/urls/py` ([issue #4](https://github.com/MyDataTaiwan/mylog14-dashboard/issues/4)).
1. Re-create database

    ```bash
    $ python3 manage.py makemigrations
    $ python3 manage.py migrate
    ```

1. Uncomment `path('dashboard/',...)`
1. You should be able to access the dashboard URL now.
