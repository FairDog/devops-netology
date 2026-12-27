# Решение задания по работе с Git
```cmd
git clone https://github.com/hashicorp/terraform.git
cd terraform
```

Репозиторий клонирован полностью

## 1. Полный хеш и комментарий коммита `aefea`

**Ответ:**

```text
aefead2207ef7e2aa5dc81a34aedf0cad4c32545 Update CHANGELOG.md
```

**Как получен ответ:**

Команда `git show` с параметрами `%H` и `%s` выводит полный хеш и комментарий коммита:

```cmd
git show -s --format="%H %s" aefea
```

## 2. Какому тегу соответствует коммит `85024d3`

**Ответ:** коммит соответствует тегу `v0.12.23`.

**Как получен ответ:**

Команда `git tag --points-at` показывает теги, которые указывают на заданный коммит:

```cmd
git tag --points-at 85024d3
```

## 3. Сколько родителей у коммита `b8d720`

**Ответ:** у коммита два родителя:

```text
56cd7859e05c36c06b56d013b55a252d0bb7e158
9ea88f22fc6269854151c571162c5bcf958bee2b
```

Следовательно, `b8d720` является merge-коммитом.

**Как получен ответ:**

Параметр `%P` выводит хеши родительских коммитов:

```cmd
git show -s --format="Commit: %H%nParents: %P%nSubject: %s" b8d720
```

## 4. Коммиты между тегами `v0.12.23` и `v0.12.24`

**Ответ:**

```text
33ff1c03bb960b332be3af2e333462dde88b279e v0.12.24
b14b74c4939dcab573326f4e3ee2a62e23e12f89 [Website] vmc provider links
3f235065b9347a758efadc92295b540ee0a5e26e Update CHANGELOG.md
6ae64e247b332925b872447e9ce869657281c2bf registry: Fix panic when server is unreachable
5c619ca1baf2e21a155fcdb4c264cc9e24a2a353 website: Remove links to the getting started guide's old location
06275647e2b53d97d4f0a19a0fec11f6d69820b5 Update CHANGELOG.md
d5f9411f5108260320064349b757f55c09bc4b80 command: Fix bug when using terraform login on Windows
4b6d06cc5dcb78af637bbb19c198faff37a066ed Update CHANGELOG.md
dd01a35078f040ca984cdd349f18d0b67e486c35 Update CHANGELOG.md
225466bc3e5f35baa5d07197bbc079345b77525e Cleanup after v0.12.23 release
```

**Как получен ответ:**

Использован диапазон `v0.12.23..v0.12.24`, который показывает коммиты, присутствующие во втором теге, но отсутствующие в первом:

```cmd
git log --format="%H %s" v0.12.23..v0.12.24
```

Формат `%H %s` выводит полный хеш и комментарий каждого коммита.

## 5. Коммит, в котором была создана функция `providerSource`

**Ответ:**

```text
Хеш: 8c928e83589d90a031f811fae52a81be7153e82f
Комментарий: main: Consult local directories as potential mirrors of providers
```

**Как получен ответ:**

Параметр `-S` позволяет найти коммиты, в которых изменилось количество вхождений строки `func providerSource(`:

```cmd
git log --all -S"func providerSource(" --format="%H %s"
```

После этого содержимое найденного коммита было проверено:

```cmd
git show 8c928e83589d90a031f811fae52a81be7153e82f
```

В изменениях файла `provider_source.go` видно добавление функции `providerSource`.

## 6. Коммиты, в которых изменялась функция `globalPluginDirs`

**Ответ:**

```text
78b12205587fe839f10d946ea3fdc06719decb05 Remove config.go and update things using its aliases
52dbf94834cb970b510f2fba853a5b49ad9b1a46 keep .terraform.d/plugins for discovery
41ab0aef7a0fe030e84018973a64135b11abcd70 Add missing OS_ARCH dir to global plugin paths
66ebff90cdfaa6938f26f908c7ebad8d547fea17 move some more plugin search path logic to command
8364383c359a6b738a436d1b7745ccdce178df47 Push plugin discovery down into command package
```

**Как получен ответ:**

Параметр `-L` позволяет просмотреть историю изменений конкретной функции:

```cmd
git log v0.12.24 -L :globalPluginDirs:plugins.go --format="%H %s" --no-patch
```

Версия `v0.12.24` указана потому, что в ней присутствуют файл `plugins.go` и функция `globalPluginDirs`.

## 7. Автор функции `synchronizedWriters`

**Ответ:** автор функции — **Martin Atkins**, электронная почта: `mart@degeneration.co.uk`.

Функция была добавлена коммитом:

```text
5ac311e2a91e381e2f52234668b49ba670aa0fe5 main: synchronize writes to VT100-faker on Windows
```

**Как получен ответ:**

Сначала по строке определения функции был найден коммит её добавления:

```cmd
git log --all -S"func synchronizedWriters(" --format="%H %an %s"
```

Затем была получена информация об авторе коммита:

```cmd
git show -s --format="Commit: %H%nAuthor: %an%nEmail: %ae%nSubject: %s" 5ac311e2a91e381e2f52234668b49ba670aa0fe5
```