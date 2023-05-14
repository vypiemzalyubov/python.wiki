Allure Reports - фреймворк для формирования отчётов о прохождении автотестов. Преимущество Allure Reports перед другими фреймворками в том, что он не зависит от языка программирования и его можно подключить к любому окружению.

## Как установить Allure Reports

Allure Reports доступен для Windows, Linux и macOS. Установка фреймворка сильно зависит от того, на какой операционной системе работает ваша машина. Подробные инструкции по установке можно найти по [ссылке](https://docs.qameta.io/allure).

#### Linux:
На машинах под управлением debian-подобных систем Allure Reports поставляется в PPA. Для установки необходимо поочерёдно ввести команды следующие команды в терминал:

```python
sudo apt-add-repository ppa:qameta/allure
sudo apt-get update 
sudo apt-get install allure

```

#### Windows:
Для Windows Allure Reports поставляется в [Scoop](https://scoop.sh/). Его необходимо отдельно установить, а затем выполнить в Powershell команду `scoop install allure`.

#### macOS:
На macOS установка производится с помощью [Homebrew](https://brew.sh/), который необходимо отдельно установить. После этого вводим в терминале команду `brew install allure` и система сама установит фреймворк.

