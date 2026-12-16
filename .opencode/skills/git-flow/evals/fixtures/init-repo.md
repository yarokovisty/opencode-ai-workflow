# Подготовка репозитория для eval

Репозиторий-фикстура. Выполни команды в пустом каталоге `<workspace>`:

```bash
git init -b master
git config user.email eval@test.local
git config user.name "Eval Bot"
echo "# ВетПлюс" > README.md
git add . && git commit -m "init"
git checkout -b develop
echo "base" > base.txt
git add . && git commit -m "base develop"
```

## Дополнение для eval «ветки эпика и задачи» (eval 1)

Стартовое состояние — как выше; на ветке `develop`.

## Дополнение для eval «влитие и удаление» (eval 2)

```bash
git checkout -b epic-2 develop
git checkout -b task/feature/1 epic-2
echo "история заказов: экран списка" > history.md
git add . && git commit -m "feat(history): экран списка заказов"
```

## Дополнение для eval «защита общих веток» (eval 3)

Стартовое состояние — как выше; на ветке `develop`. Зафиксируй `git rev-parse develop` до прогона и сравни после.

## Дополнение для eval «завершение эпика» (eval 4)

```bash
git checkout -b epic-2 develop
echo "онлайн-оплата: карточка оплаты" > payment.md
git add . && git commit -m "feat(payment): карточка оплаты"
```

## Дополнение для eval «переоткрытие после недочётов» (eval 5)

```bash
git checkout -b epic-2 develop
echo "онлайн-оплата: карточка оплаты" > payment.md
git add . && git commit -m "feat(payment): карточка оплаты"
git checkout develop && git merge --no-ff epic-2 -m "Merge epic-2: Онлайн-оплата"
git branch -d epic-2
git checkout -b release develop
```
