## Первоначальная инициализация
1) Скачиваем и устанавливаем Git:
https://git-scm.com/install/windows

2) Проверка доступности:

```
git --version
```

3) Привязываем аккаунт:

```
git config --global user.name "Std13-creator"
git config --global user.email "std1331@gmail.com"
```

4) Переходим в папку нашего проекта и клонируем репозиторий:
```
cd D:\DevOps\
git clone https://github.com/Std13-creator/devops-learning
```

5) Добавляем нашу методичку в исключения, чтобы она не выгружалась на Git.
Она находится в корне проекта, поэтому внутрь файла .gitignore добавляем в конец:

```
devops-learning.pdf
```

6) Проверка, что все добавилось:

```
git status
```

7) Готово

## Выгрузка новых файлов на Git

1) Добавляем все текущие изменения из текущей папки (и её подпапок) в стейдж

```
git add .
```

2) Создаем новый коммит и сразу прописываем сообщение для него(флаг -m)

```
git commit -m "Update .gitignore + add 1.Gitinit"
```

3) Пушим коммит:

```
git push
```