# Tampilan Django To-Do List
![To-Do-List](docs/to-do-list.png)

# Cara menjalankan Code:
- docker-compose up -d --build
- docker-compose exec web python manage.py migrate
- docker-compose exec web python manage.py collectstatic --no-input
