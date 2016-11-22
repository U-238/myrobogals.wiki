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

## Next phase

Changes required before deployment to production. For each version upgrade, I've looked through the Django release notes for that version and noted issues that may affect myRobogals:

### Django 1.6
* Maybe enable persistent database connections: https://docs.djangoproject.com/en/1.10/ref/databases/#persistent-database-connections
* Time zone-aware day, month, and week_day lookups. MySQL needs the timezones imported: https://dev.mysql.com/doc/refman/en/mysql-tzinfo-to-sql.html
* All BooleanFields must specify a default value (lack of a default value is no longer assumed to be False)
* Some changes have been made to password resets. Confirm that it still works.

### Django 1.7
* Schema migrations are now native in Django, rather than through the "south" plugin. Therefore, this also seems like a good version to reset the migrations and take the current database structure as "initial 0001" (because the current migrations are broken).
* Remove autodiscover() from urls.conf
* Some changes to SelectDateWidget. Check whether ours still works properly.
* Check whether this affects us: "Field.choices now allows you to customize the “empty choice” label by including a tuple with an empty string or None for the key and the custom label as the value. The default blank option "----------" will be omitted in this case."

### Timezone-related changes required before deployment
myRobogals is using the pytz library for timezone conversions, but Django 1.4 introduced timezone support into Django natively. A few things need to be fixed up as a consequence:

* Modify the Event model (workshops) and some associated views to reflect that all times will be stored as UTC, but displayed in local time. Currently, the Event times are stored as local time.
* Look at all uses of datetime to ensure they are all timezone-aware (most of them already are - workshops were a notable exception)
* Set active timezone: https://docs.djangoproject.com/en/1.10/ref/utils/#django.utils.timezone.activate
* Make sure that selection by date range works properly (e.g. reports)
* General review of timezone-aware code

### Other critical fixes before deployment
* "rgmedia" files are referenced with a starting slash, but they shouldn't be. These should be using the new staticfiles paradigm anyway

### Deployment to production
* Deploy new code to server
* Manually modify database structure (after taking a backup)
* Delete all existing migrations, and use makemigrations --initial (something like that?) to set this structure as the initial.
* Run script to convert existing Event (workshop) times in the database to UTC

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