# Community Member

## How to Contribute i18n Updates 

1. Find the i18n file of the target language.
    1. Go to `locale/<language>`
    1. If you can not find your target language, please open an issue on GitHub.
1. Update the i18n raw file (.po).
    1. Clone this project to your GitHub account
    1. Edit the i18n raw file
    1. Commit your updates
1. Send a pull request (PR).
    1. Share your work on #mylog14 channel on g0v Slack. Let's the community to celebrate your contribution!
1. Wait for PR review.
    1. If the review is pass, your work will benefit the global users in the next release.

# Developer

## How to Deploy i18n Updates

1. Generate or update the i18n raw file (.po)

    If the language is newly supported, generate by

    ```
    # The <language> will be the same as the dirname locale/<language>.
    # Example:
    #     English: en
    #     Traditional Chinese: zh_Hant
    $ python3 manage.py makemessages -l <language>
    ```

    Else, update by

    ```
    $ python3 manage.py makemessages
    ```

1. Generate the i18n binary file (.mo)

    ```
    $ python3 manage.py compilemessages
    ```

# References

1. [Django 國際化（一）- 在 template 、views、models 新增 i18n 標籤生成 .po & .mo 檔](https://medium.com/@zoejoyuliao/django-%E5%9C%8B%E9%9A%9B%E5%8C%96-i18n-%E4%B8%80-%E5%9C%A8-template-%E6%96%B0%E5%A2%9E-i18n-%E6%A8%99%E7%B1%A4%E7%94%9F%E6%88%90-po-mo-%E6%AA%94-1d41f2fcfc78)
2. [埋坑: Django 多國語言](https://medium.com/@lililala/%E5%9F%8B%E5%9D%91%E5%AF%A6%E9%A9%97%E5%AE%A4-django-%E5%A4%9A%E5%9C%8B%E8%AA%9E%E8%A8%80-ef73f359332e)