# Синхронизация субтитров
## Идея:
Пусть у нас есть звуковой файл (подкаст, звуковая дорожка фильма) и текст для него (без синхронизации). Хотелось бы автоматически подогнать этот файл под дорожку и получить синхронизированные субтитры (например, в виде .srt-файла).
Ожидаемая функциональность:
Автоматическая синхронизация субтитров со звуковой дорожкой.
## Команда:
1. Веслогузова Александра
2. Павлюченко Денис
3. Тищенко Дмитрий

## Зависимости
* CMU Sphinx4 prealpha5 http://cmusphinx.sourceforge.net/
    * sphinx4-core
    * sphinx4-data
* JAVE 1.0.2 http://www.sauronsoftware.it/projects/jave/index.php

## Инструкции по установке зависимостей
Всё ставится из сорцов.
* CMU Sphinx:
    * Ставится из сорцов в локальный Maven-репозиторий
* JAVE
    * Бинарники с документами находятся в проекте: thirdparty/jave-1.0.2
    * Установите их в локальный Maven-репозиторий: mvn install:install-file -Dfile=Документы/devdays/subsynchronize/thirdparty/jave-1.0.2/jave-1.0.2.jar -DgroupId=it.sauronsoftware.jave -DartifactId=jave -Dversion=1.0.2 -Dpackaging=jar

Github: https://github.com/avesloguzova/subsinchronize
