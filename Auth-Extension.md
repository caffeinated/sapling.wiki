`auth_check()`
--------------
To determine if the user is already logged into your application, you may use the `auth_check` method, which will return `true` if the user is authenticated:

```twig
{% if (auth_check()) %}
    {# The user is logged in... #}
{% endif %}
```

`auth_guest()`
--------------
To determine if the user is simply a guest, you may use the `auth_guest` method, which will return `true` if the user is a guest:

```twig
{% if (auth_guest()) %}
    {# The user is a guest... #}
{% endif %}
```

`auth_user()`
-------------
You may access the authenticated user via the `auth_user` method:

```twig
{% set user = auth_user() %}
```