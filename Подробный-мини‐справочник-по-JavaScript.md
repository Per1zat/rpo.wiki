
***
JavaScript – это язык программирования, используемый для создания интерактивных веб-приложений. Он позволяет работать с элементами страницы, обрабатывать события, взаимодействовать с сервером и управлять состоянием приложения.

**1. Основы JavaScript**

JavaScript поддерживает динамическую типизацию, что означает, что переменные могут хранить данные разных типов без явного указания типа.

Переменные:

let – переменная, которая может менять значение.
const – переменная, значение которой нельзя изменить.
var (устаревший) – аналог let, но с отличиями в области видимости.
let name = "Alice";  
const age = 25;  

Операторы:

Арифметические (+, -, *, /, %, **).
Сравнения (==, ===, !=, !==, >, <, >=, <=).
Логические (&&, ||, !).
Присваивания (=, +=, -=, *=, /=).

`let a = 5, b = 10;
console.log(a + b);  // 15
console.log(a > b);  // false
console.log(a === 5 && b === 10);  // true`

Условия:

`if (age >= 18) {
    console.log("Вам можно голосовать");
} else {
    console.log("Вам нет 18 лет");
}`

**2. Работа с массивами и объектами**

Массивы – это структуры данных, содержащие список элементов.

`let numbers = [1, 2, 3, 4, 5];
console.log(numbers[0]);  // 1
numbers.push(6);  // Добавить в конец
numbers.pop();  // Удалить последний элемент`

Методы массивов:

map(), filter(), reduce(), forEach(), slice(), splice().
Объекты – это коллекции пар "ключ-значение".

`let user = {
    name: "Alice",
    age: 25,
    city: "New York"
};

console.log(user.name);  // Alice`

**3. Функции в JavaScript**

Функции позволяют переиспользовать код.

Обычная функция:

`function greet(name) {
    return "Hello, " + name;
}
console.log(greet("Bob"));
Стрелочная функция:

const greet = (name) => `Hello, ${name}`;
console.log(greet("Alice"));`

Функции первого класса
Функции могут передаваться как аргументы или возвращаться как значения.

`function operation(a, b, func) {
    return func(a, b);
}
console.log(operation(2, 3, (x, y) => x + y));  // 5
`
**4. Обработка событий**

JavaScript позволяет отслеживать действия пользователя (клики, нажатия клавиш).

`document.getElementById("btn").addEventListener("click", function() {
    alert("Кнопка нажата!");
});`

**5. Работа с DOM**

DOM (Document Object Model) – это представление HTML-страницы в виде дерева объектов.

Изменение элементов:

`document.querySelector("h1").innerText = "Новый заголовок";
document.querySelector(".box").style.color = "red";`
Создание новых элементов:

`let newElement = document.createElement("p");
newElement.textContent = "Привет, мир!";
document.body.appendChild(newElement);`

**6. Асинхронные операции (AJAX, Fetch, API)**

Асинхронный код выполняется в фоновом режиме, не блокируя выполнение скрипта.

Пример fetch() запроса к API:

`fetch("https://jsonplaceholder.typicode.com/todos/1")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error("Ошибка:", error));
async/await – удобный способ работы с асинхронными операциями.

async function fetchData() {
    try {
        let response = await fetch("https://jsonplaceholder.typicode.com/todos/1");
        let data = await response.json();
        console.log(data);
    } catch (error) {
        console.log("Ошибка:", error);
    }
}
fetchData();`

**7. Объектно-ориентированное программирование (ООП) в JavaScript**

JavaScript поддерживает прототипное наследование и классы.

`class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    greet() {
        console.log(`Привет, меня зовут ${this.name}`);
    }
}

let user = new Person("Alice", 25);
user.greet();`

**8. Работа с хранилищем (localStorage, sessionStorage)**

localStorage – хранит данные постоянно, пока их не удалят.

`localStorage.setItem("username", "Alice");
console.log(localStorage.getItem("username"));  // Alice
sessionStorage – удаляется после закрытия вкладки.

sessionStorage.setItem("sessionData", "Hello!");`

**9. Работа с WebSocket**

WebSocket позволяет устанавливать двустороннюю связь между клиентом и сервером.

`const socket = new WebSocket("ws://example.com/socket");`

`socket.onopen = function() {
    console.log("Соединение установлено");
    socket.send("Привет, сервер!");
};

socket.onmessage = function(event) {
    console.log("Сообщение от сервера: " + event.data);
};`

**10. Использование фреймворков (React, Vue, Angular)**

Фреймворки помогают управлять состоянием и компонентами в приложении.

React (пример компонента):

`function App() {
    return <h1>Привет, React!</h1>;
}`
Vue.js (пример компонента):

`const app = Vue.createApp({
    data() {
        return { message: "Привет, Vue!" };
    }
});
app.mount("#app");`

**11. Работа с тестированием (Jest, Cypress)**

Юнит-тесты позволяют проверить правильность кода.

Тест с Jest:

`test("проверка суммы", () => {
    expect(2 + 2).toBe(4);
});`

**12. Оптимизация производительности**

Использование Lazy Loading для загрузки ресурсов по требованию.
Минимизация DOM-операций.
Оптимизация рендеринга в React/Vue (useMemo, computed).

**Заключение**
JavaScript – мощный язык для создания веб-приложений. Он позволяет работать с браузером, сервером, данными, интерфейсами и многим другим. Освоение этих тем поможет студентам уверенно разрабатывать современные веб-приложения. 🚀