# Парсер ini файлов
С помощью данного парсера можно читать значения записанные в ini файле.  
Для этого реализован класс `ini_parser`, который в конструкторе принимает путь до ini файла.
***
## Пример использования:
```
;  файл test.ini

[DB_Section]
host=localhost

[Server_Section]
port=8080
```

```
#include "iniParser.h"
#include <iostream>
int main()
{
    ini_parser parser("../test.ini");

    std::string DB_host = parser.get_value<std::string>("DB_Section", "host");
    int port = parser.get_value<int>("Server_Section","port");

    std::cout<< DB_host << std::endl;  //    localhost
    std::cout<< port; //  8080
    
    return 0;
}
```
***
## Подключение к проекту:
- Это header-only проект. Нужно только подключить файл `#include "iniParser.h"`. Никаких прочих зависимостей нет. Компилировать файл тоже необходимости нет.