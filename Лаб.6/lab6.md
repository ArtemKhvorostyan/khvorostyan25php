# Лабораторна робота №6

## PHP - код

```
<form action="create.php" method="GET">
        <label for="title">Назва завдання:</label><br>
        <input type="text" id="title" name="title" required>
        <br><br>

        <label for="description">Опис завдання:</label><br>
        <textarea id="description" name="description" required></textarea>
        <br><br>

        <label for="priority">Пріоритет:</label><br>
        <select id="priority" name="priority">
            <option value="Low">Low</option>
            <option value="Medium">Medium</option>
            <option value="High">High</option>
        </select>
        <br><br>
```

![screenshot](screenshot.lab6.png)

## Контрольні запитання

# 1.
GET передає дані через URL, POST — у тілі HTTP-запиту.
GET підходить для отримання інформації, POST — для надсилання або зміни даних.
GET можна зберігати в закладках браузера, POST зазвичай не використовують для цього.

# 2.
GET підходить для пошуку, фільтрації та передавання несекретних параметрів. Паролі не можна передавати через GET, оскільки вони відображаються в URL та можуть потрапити в історію браузера, журнали сервера або сторонні системи. Для паролів використовують POST разом із HTTPS.

# 3.
Визначає адресу файлу або сторінки, на яку буде надіслано дані форми.

# 4.
PHP використовує значення атрибута name кожного поля форми.

# 5.
var_dump() - виводить інформацію про тип і значення змінних.
`<pre>` - зберігає форматування тексту, роблячи результат зручним для читання.
