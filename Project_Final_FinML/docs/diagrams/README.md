# Описание диаграмм

Все диаграммы находятся в папке `docs\diagrams` и выполнены в редактируемом формате PlantUML.

## Список файлов

- `docs\diagrams\business-process-before.puml` - процесс модерации до внедрения ML-системы.
- `docs\diagrams\business-process-after.puml` - процесс модерации после внедрения ML-системы.
- `docs\diagrams\data-model.puml` - ER-модель данных.
- `docs\diagrams\system-architecture.puml` - распределенная архитектура решения.
- `docs\diagrams\uml-components.puml` - UML-диаграмма компонентов.
- `docs\diagrams\uml-classes.puml` - UML-диаграмма классов.
- `docs\diagrams\uml-use-cases.puml` - UML-диаграмма прецедентов.
- `docs\diagrams\uml-sequence.puml` - UML-диаграмма последовательности обработки комментария.

## Как редактировать

Файлы `.puml` можно открыть в любой IDE с поддержкой PlantUML. Например, в VS Code можно использовать расширение PlantUML и просматривать диаграммы прямо из исходного текста.

## Что важно для задания

В диаграммах показано:

- чем процесс до внедрения отличается от процесса после внедрения;
- почему хранение данных распределенное;
- как связаны компоненты ingestion, preprocessing, inference, moderation queue, analytics и model registry;
- как пользовательские роли взаимодействуют с системой;
- как решение модели передается модератору и возвращается в обучающие данные.


## PNG-визуализации

Для удобной защиты рядом с PlantUML-файлами подготовлены PNG-превью:

- `images/business-process-before.png` - процесс до внедрения ML-системы.
- `images/business-process-after.png` - процесс после внедрения ML-системы.
- `images/data-model.png` - структура данных и распределённое хранение.
- `images/system-architecture.png` - архитектура ML-системы.
- `images/uml-components.png` - UML-компоненты.
- `images/uml-classes.png` - UML-классы.
- `images/uml-use-cases.png` - UML-прецеденты.
- `images/uml-sequence.png` - UML-последовательность.
