# Зависимости в gradle/app:
1. В файле `gradle/app` найти блок `dependencies{...}`
1. Далее найти последнюю запись в блоке, после чего отступ в одну строку от предыдущей подключенной зависимости
1. Добавить свою зависимость
1. Номер версии зависимости вынести в отдельную переменную и положить в файл `gradle/build.gradle`.<br /> Оформить по примеру (_см. раздел_ **"Номер зависимости в gradle/build.gradle"**).

#### example:<br />
> dependency{<br />
> ... <br />
> //dependencyFirstName<br />
> compile "...:${rootProject.ext.dependencyFirstName}" <br />
> kapt "...:${rootProject.ext.dependencyFirstName}" <br />
> <br />
> //dependencySecondName<br />
> compile "...:${rootProject.ext.dependencySecondName}" <br />
> kapt "...:${rootProject.ext.dependencySecondName}" <br />
> <br />
>}
<br />
<br />

# Номер зависимости в gradle/build.gradle
1. В файле `gradle/build.gradle` найти блок `ext{...}`
1. Найти последнюю запись и перейти на новую строчку
1. Имя переменной должно совпадать с названием зависимости

#### example:<br />
> ext{ <br />
> ... <br />
> dependencyFirstName = "1.1.3" <br />
> dependencySecondName = "2.2.6" <br />
> } <br />
