# Тестирование ролей Ansible

## Что тестировать?

При тестировании ролей главным образом следует сосредоточиться на этих основных этапах:

- Проверка синткасиса
- Роль может выполняется без ошибок
- Идемпотентность роли
- Роль дейстивтельно делает что нам необходимо

## Инструменты

Хоть сейчас и хватает инструментов, которые (на вервый) взгляд помогут вам упростить процесс тестирования, в большинстве случаев все же лучше использовать Vagrant напрямую.

### VirtualBox

Почему? Я долгое время использовал Paralles Desktop, но вот с новой политикой лицензирование получается достаточно дорогое удовольствие. К тому же в большинстве случаев у ваш колега на 90% будет юзать связку Vagrant + VirtualBox.

### Vagrant

Большинство инструментов просто за вас генерируют `Vagrantfile` по шаблону основывясь на файле конфигурации, но фактически того же самого можно добиться и без дополнительных средств. Примеры `Vagrantfile`:

- https://github.com/OneManOpsTeam/ansible-sandbox/blob/master/Vagrantfile
- https://github.com/bertvv/ansible-skeleton/blob/master/Vagrantfile

You don't need to edit the `Vagrantfile`. Hosts are defined in a simple Yaml format. Setting up a multiple-VM Vagrant environment becomes almost trivial!

### Google Cloud

На сколько мне известно Google единственный кто использует минутную тарификацию. Для запуска тестов в облаке - самый экономичный вариант

## Ресурсы

- [Testing Ansible Roles with Travis CI on GitHub](https://servercheck.in/blog/testing-ansible-roles-travis-ci-github)

## Примеры

- https://github.com/gitpocket/ansible-skeleton
