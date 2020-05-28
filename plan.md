## 0.7.1

1. Multi-tenant.

## 0.7.2

1. Spider plugin: modify settings online, include MIDDLEWARE dicts.



## 1.0

1. Default security configiration change:
    1. Default enable ssl, http port bind only on 127.0.0.1 (easy to make reverse proxy to add ssl support to wider use)
    2. Default require agent registering.
    3. default no user register open.


Other features:
* add target field to spider, and config multi items using the same "Spider" of scrapy project with different config.
* spider settings inheriting, owner can config a project level settings, spider can inherit or override settings.
* spider plugin, a third-party library and a bunch of settings can be applied together, to provide some additional function such as file downloading and storing, or spider state sharing between runs.
