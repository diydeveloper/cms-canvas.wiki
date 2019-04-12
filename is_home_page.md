## USAGE
Returns true if the current page is the home page.

```
{% if is_home_page() %}
    <body class="home">
{% else %}
    <body class="page">
{% endif %}
```