1. Необходимо создать базу данных testtask
2. Внести настройки подключения db.properties в /WEB-INF/database
3. Для первого запуска необходимо установить параметр init.enabled=true, чтобы создать таблицы в базе данных и внести начальные данные в таблицу customer.
4. Для авторизации необходимо выполнить POST-запрос: http://127.0.0.1:8080/task-1.0/auth/login. С телом: {"login":"testtask", "password":"12345678"}. Добавить заголовок Content-Type: application/json. В ответе придёт JSON Web Token. 
5. Для выполнения других запросов необходимо добавить заголово в следующем формате Authorization:Bearer <JSON Web Token>