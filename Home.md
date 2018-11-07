## Introduction

### Background

In a Django project, a lot of tables are used to display the information stored
 in DB. However, with the time goes by, the DB grows bigger and bigger, such 
 that the table needs more time to load the content. In this case, reducing the 
 loading time becomes the most import task for software developers. 
 The common used way is using the server side processing table, which just loads
  a small part of the information at each time. 

To use the server side processing table, we have two options: either we develop 
a new one, or we just use the one implemented by someone else. For the first one,
 we have to invest a lot of time and energy, besides that we also make sure it 
 can be used anywhere. That's pretty difficult and less interesting for me 
 (thinking of the javascript code). For the second option, actually we just need
  to customize it. That's easy to achieve.

[datatables](https://datatables.net/) is a javascript package, which provides 
a lot of nice functions including the server side processing. However, using it 
in a Django project is not easy. To simplify its usage, I decided to implement 
a small package.

### Brief

**sspdatatables** is a python package for Django project. It uses the 
[datatables](https://datatables.net/) package and provides a nice 
Django-project-friendly interface for implementing the server side processing table.

Using this package you can implement not only a filterable, orderable and server
 side processing table. In common case, you don't even need to define the query 
 function, I already did it for you.

### Package Structure
```
sspdatatables
|   __init__.py
|   apps.py
|   datatables.py
|   forms.py
|
|---utils
|   |   __init__.py
|   |   decorator.py
|   |   enum.py
|   |   data_type_ensure.py
|
|---templates
|   |
|   |---datatables
|   |   |
|   |   |---html
|   |   |   table.html
|   |   |
|   |   |---js
|   |   |   footer.js
|   |   |   general.js
|   |
|---templatetags
    |   __init__.py
    |   form_field.py
|
|---tests
    |    __init__.py
    |    test_data_type_ensure_doctest.txt
    |    test_enum_doctest.txt
```
