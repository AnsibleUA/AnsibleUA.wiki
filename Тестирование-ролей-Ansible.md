На этой странице описаны процедуры тестирования, а также некоторые соглашения и рекомендации при на и стандартов через наши роли.

## Тестовое окружение

Для тестирования ролей используется Travis CI

* Проверка синтакиса Sytax checking is performed with the ansible-playbook --syntax-check option.
Function tests are run using the main.yml playbook in the tests directory.