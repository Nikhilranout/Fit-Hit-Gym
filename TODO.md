# Fix Google and GitHub Login/Logout Issues

## Steps to Complete:
1. [x] Update gym/myproject/settings.py: Add 'django.contrib.auth.backends.ModelBackend' to AUTHENTICATION_BACKENDS, change ACCOUNT_LOGOUT_REDIRECT_URL to 'login', set SOCIALACCOUNT_LOGIN_ON_GET=False.
2. [x] Update gym/app/views.py: In the login view, add check for authenticated users to redirect to 'index'.
3. [x] Update gym/app/templates/login.html: Add conditional display for login/logout links based on user authentication.

## Followup Steps:
- Run `python manage.py runserver` to test login/logout functionality.
- Verify that logout properly logs out users and redirects to login page.
- Check that clicking login buttons when logged in redirects to home without re-login.
