## Purpose
* A myRobogals that new developers can easily build upon

## Principal goals
* Upgrade myRobogals to the latest Django version
* Remove any copy-pasted Django code from myRobogals and instead access those features through the proper APIs
* Document the existing code with comments that allow developers to better understand it
* Create a sample dataset and easy instructions for new developers

## 22 Nov 2016 status
* myRobogals now uses the built-in auth and admin modules (big achievement!)
* Upgraded to Django 1.5.12 (from 1.3.7)
* Performance seems reasonably reliable. Still a few bugs to stamp out.
* Some manual database modifications will be required when these changes are deployed to production. These have been documented.

## 30 Dec 2016 status
* Updated to Django 1.7.11
* Created initial schemas that actually work
* Enabled Django timezone features
* Made most DateTime objects timezone-aware
* Deployed new myRobogals to production and updated database structure. Converted datetimes in production database to UTC.

### Version upgrades to-do
* Some changes have been made to password resets. Confirm that it still works.
* "rgmedia" files are referenced with a starting slash, but they shouldn't be. These should be using the new staticfiles paradigm anyway

### Prepare for developers
* Create a sample data set
* Create instructions for new developers

**Other developers can start building upon myRobogals at this point! Breakthrough!**

## Further version upgrades

### Django 1.8
* Database table changes for built-in Django modules. Migrations should apply these (now that migrations actually work again) but just noting them anyway: User.email max_length is now 254. User.last_login default value is now NULL. Remove name column from django_content_type table.
* Run script on production after deployment, to set last_login = NULL for users that have never logged in
* Supports MySQL 5.5 at a minimum
* Update format of urls.py: https://docs.djangoproject.com/en/1.10/releases/1.8/#django-conf-urls-patterns
* Update format of template-related settings: https://docs.djangoproject.com/en/1.10/releases/1.8/#template-related-settings
* django.core.context_processors moved to django.template.context_processors (need to update settings.py)

### Django 1.9
* Custom handler404 view must return a response with an HTTP 404 status code. Use HttpResponseNotFound or pass status=404 to the HttpResponse. Ensure that our custom 404 page does this.
* Update urls.py: https://docs.djangoproject.com/en/1.10/releases/1.9/#passing-a-3-tuple-or-an-app-name-to-include

### Django 1.10
* User.username max_length increased to 150. Migrations should apply this to the database automatically, but worth checking.
* Need to add back 'django.contrib.auth.hashers.SHA1PasswordHasher' to PASSWORD_HASHERS in settings.py so that old passwords keep working.
* May need to adjust these settings because there are a few very large POST forms in myRobogals: https://docs.djangoproject.com/en/1.10/releases/1.10/#maximum-size-of-a-request-body-and-the-number-of-get-post-parameters-is-limited

### For future consideration
Django has announced that Django 1.11 will be the last version to support Python 2, and that Django 1.11 will be supported for security updates until 2020. That is the same year when the Python project will stop releasing updates for Python 2. Therefore, the myRobogals code base should be updated to Python 3 by 2020.

### Other
* Comments
* Unit tests
* Fix email sending
* Fix SMS sending