# Подготовка репозитория для eval

Репозиторий-фикстура без remote. Выполни команды в пустом каталоге `<workspace>`:

```bash
git init -b master
git config user.email eval@test.local
git config user.name "Eval Bot"
echo "# ВетПлюс" > README.md
git add . && git commit -m "init"
git checkout -b develop
echo "base" > base.txt
git add . && git commit -m "base develop"
git checkout -b epic-4 develop
git checkout -b task/feature/1 epic-4
```

## Дополнение для eval «ПР текстом» (eval 1)

```bash
echo "# История заказов" > history.md
git add . && git commit -m "feat(history): экран списка заказов"
echo "pagination" >> history.md
git add . && git commit -m "feat(history): постраничная загрузка"
```

## Дополнение для eval «пустой диф» (eval 2)

Стартовое состояние — как выше, на ветке `task/bugfix/5` без коммитов:

```bash
git checkout -b task/bugfix/5 epic-4
```
