1. Убедитесь, что установлен Python 3.9+
2. Создайте виртуальное окружение:

python -m venv venv
source venv/bin/activate    # Mac/Linux
venv\Scripts\activate       # Windows
cd shop_project

3. Установите зависимости:

pip install django djangorestframework djangorestframework-simplejwt drf-spectacular


4. 1.  docker-compose up --build

         # ...либо...

4. 2. Выполните миграции:

python manage.py makemigrations
python manage.py migrate

5. Создайте суперпользователя (логин: admin, пароль: admin123 или любой другой):

python manage.py createsuperuser

6. Запустите сервер разработки:

python manage.py runserver

1) Откройте документацию: http://localhost:8001/api/docs/
2) Получите JWT-токен:
- POST /api/token/
- username: admin
- password: ваш_пароль
3) Нажмите кнопку Authorize (вверху справа) и вставьте:

Bearer ваш_access_токен

4) Теперь можно выполнять все CRUD-операции.

конец

5) docker-compose down


## Важные файлы

- `shop/models.py` — модели (4 связанные таблицы)
- `shop/views.py` — ViewSet'ы с permission_classes=[IsAuthenticated]
- `shop/serializers.py` — сериализаторы
- `shop_project/settings.py` — глобальная JWT-аутентификация и пагинация
- `shop_project/urls.py` — роутер и Swagger-эндпоинты