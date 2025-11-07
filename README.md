# Практическое задание № 8.
## Выполнил: Еремин Кирилл Денисович, ЭФБО-10-23

#### Было выполнено создание проекта Firebase и привязка FlutterFire:
**1. Установка CLI**
```bash
dart pub global activate flutterfire_cli
```

**2. Установка инструментов для Firebase**
```bash
npm install -g firebase-tools
```

**3. Вход в Firebase**
```bash
firebase login
```

**4. Создание и привязка проекта**
```bash
dart pub global run flutterfire_cli:flutterfire configure --project=fir-notes-app-eremin
```

**5. Создание коллекции в FireStore**
![](collection_create.png)

![](collection_create_2.png)

**6. Настройка учебных правил**
![](rules.png)

**7. Аутентификация**
```dart
// lib/main.dart
import 'package:firebase_auth/firebase_auth.dart';

// Добавить в void main()
await FirebaseAuth.instance.signInAnonymously();
```
Замена правил Firestore:
![](change_rules.png)

**8. Владение данными пользователя**
(Не получилось реализовать)