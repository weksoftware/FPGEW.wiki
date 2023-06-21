# Функции игрового цикла
Функции игрового цикла — это функции, используемые для построения основного цикла вашей программы.
## fpgew::run()
_модуль main_
***
```c++
bool run()
```
Основная функция игрового цикла.
 
### Возвращаемое значение
Возвращает `true` если окно открыто и `false`, если окно было закрыто.

### Пример использования
Пример использования можно найти [здесь](https://github.com/weksoftware/FPGEW/wiki/Examples#%D0%BC%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BA%D0%BE%D0%B4%D0%B0).

## fpgew::start()
_модуль main_
***
```c++
bool start(Scene scene)
```
Основная функция игрового цикла.

### Аргументы
Принимает `fpgew::Scene scene`.

### Возвращаемое значение
Возвращает `true` если выполняется впервые, иначе `false`.

### Пример использования
Пример использования можно найти [здесь](https://github.com/weksoftware/FPGEW/wiki/Examples#%D0%BC%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BA%D0%BE%D0%B4%D0%B0).

## fpgew::close()
_модуль main_
***
```c++
bool close()
```
Основная функция игрового цикла. Обрабатывает закрытие окна пользователем.
 
### Возвращаемое значение
Возвращает `true` если пришло событие закрытия окна, иначе `false`.

### Пример использования
Пример использования можно найти [здесь](https://github.com/weksoftware/FPGEW/wiki/Examples#%D0%BC%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BA%D0%BE%D0%B4%D0%B0).

## fpgew::update_engine()
_модуль main_
***
```c++
void update_engine(Scene &scene)
```
Основная функция игрового цикла. Обновляет Engine, управляет всеми внутренними функциями.

### Аргументы
Принимает `fpgew::Scene &scene`.

### Пример использования
Пример использования можно найти [здесь](https://github.com/weksoftware/FPGEW/wiki/Examples#%D0%BC%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BA%D0%BE%D0%B4%D0%B0).

# Функции работы с сетью
Функции работы с сетью позволяют отправлять GET и POST запросы.
## fpgew::http_get_request()
_модуль main_
***
```c++
fpgew::http_response http_get_request(std::string url);
```
Совершает GET http запрос.

### Аргументы
Принимает `std::string url`.

### Возвращаемое значение
Возвращает `fpgew::http_response`.

### Пример использования
Пример использования можно найти [здесь](https://github.com/weksoftware/FPGEW/wiki/Examples#%D0%BC%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BA%D0%BE%D0%B4%D0%B0).

## fpgew::https_get_request()
_модуль https_
***
```c++
fpgew::https_response https_get_request(std::string url);
```
Совершает GET https запрос.

### Аргументы
Принимает `std::string url`.

### Возвращаемое значение
Возвращает `fpgew::https_response`.

### Пример использования
Пример использования можно найти [здесь](https://github.com/weksoftware/FPGEW/wiki/Examples#%D0%BC%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BA%D0%BE%D0%B4%D0%B0).

## fpgew::http_get_image()
_модуль main_
***
```c++
fpgew::http_image http_get_image(std::string url);
```
Совершает GET http запрос и получает изображение, которое можно использовать в качестве текстуры объектов.

### Аргументы
Принимает `std::string`.

### Возвращаемое значение
Возвращает `fpgew::http_image url`.

### Пример использования
Пример использования можно найти [здесь](https://github.com/weksoftware/FPGEW/wiki/Examples#%D0%BC%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BA%D0%BE%D0%B4%D0%B0).

## fpgew::https_get_image()
_модуль https_
***
```c++
fpgew::https_image https_get_image(std::string url);
```
Совершает GET https запрос и получает изображение, которое можно использовать в качестве текстуры объектов.

### Аргументы
Принимает `std::string url`.

### Возвращаемое значение
Возвращает `fpgew::https_image`.

### Пример использования
Пример использования можно найти [здесь](https://github.com/weksoftware/FPGEW/wiki/Examples#%D0%BC%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BA%D0%BE%D0%B4%D0%B0).

## fpgew::http_post_request()
_модуль main_
***
```c++
fpgew::http_request http_post_request(std::string url, std::string body);
```
Совершает POST http запрос.

### Аргументы
Принимает `std::string url`, `std::string body`.

### Возвращаемое значение
Возвращает `fpgew::http_request`.

### Пример использования
Пример использования можно найти [здесь](https://github.com/weksoftware/FPGEW/wiki/Examples#%D0%BC%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BA%D0%BE%D0%B4%D0%B0).

## fpgew::https_post_request()
_модуль https_
***
```c++
fpgew::https_request https_post_request(std::string url, std::string body);
```
Совершает POST https запрос.

### Аргументы
Принимает `std::string url`, `std::string body`.

### Возвращаемое значение
Возвращает `fpgew::https_request`.

### Пример использования
Пример использования можно найти [здесь](https://github.com/weksoftware/FPGEW/wiki/Examples#%D0%BC%D0%B8%D0%BD%D0%B8%D0%BC%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D0%BA%D0%BE%D0%B4%D0%B0).