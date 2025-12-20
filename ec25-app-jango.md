
# Installation

- Conda create an environment
- Pip install requirements
- 
```
   #ALLOWED_HOSTS = os.getenv('DJANGO_ALLOWED_HOSTS', 'localhost,127.0.0.1').split(',')
    ALLOWED_HOSTS=["*"]
    # Add other trusted origins with their scheme (http/https)
    CSRF_TRUSTED_ORIGINS = ['https://survey.byteones.click','https://zeros.byteones.click']
    SECURE_PROXY_SSL_HEADER = ('HTTP_X_FORWARDED_PROTO', 'https')
```

## References

- sambhavipd
  - https://hellosambhavi.com/django-htmx
  - https://hellosambhavi.com/simple-django-tip-1
  - https://github.com/SambhaviPD/hashnode-blog-code/
  - https://hellosambhavi.com/notes-from-a-course-that-helped-me-integrate-django-and-vue
- https://realpython.com/python-django-blog/
- https://tomdekan.com/articles/vue-auth

# Tutorial

- [Django in 20 minutes](https://www.youtube.com/watch?v=nGIg40xs9e4&t=442s)
- 

