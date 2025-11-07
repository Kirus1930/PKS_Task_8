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

(Не получилось реализовать)

**8. Валидация и UX**
```dart
// lib/notes_page.dart
// Добавление заметки
Future<void> _createNote() async {
    if (!_formKey.currentState!.validate()) return;

    setState(() => _isLoading = true);

    try {
      final title = _titleCtrl.text.trim();
      final content = _contentCtrl.text.trim();

      final now = Timestamp.now();
      await _db.collection('notes').add({
        'title': title,
        'content': content,
        'createdAt': now,
        'updatedAt': now,
      });

      _titleCtrl.clear();
      _contentCtrl.clear();

      if (mounted) {
        Navigator.pop(context);
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(
            content: Text('Заметка успешно создана'),
            backgroundColor: Colors.green,
          ),
        );
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text('Ошибка при создании: $e'),
            backgroundColor: Colors.red,
          ),
        );
      }
    } finally {
      if (mounted) {
        setState(() => _isLoading = false);
      }
    }
  }
// Редактирование заметки
  Future<void> _updateNote(
    DocumentReference ref,
    String title,
    String content,
  ) async {
    if (title.trim().isEmpty) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(
            content: Text('Заголовок не может быть пустым'),
            backgroundColor: Colors.red,
          ),
        );
      }
      return;
    }

    setState(() => _isLoading = true);

    try {
      await ref.update({
        'title': title,
        'content': content,
        'updatedAt': Timestamp.now(),
      });

      if (mounted) {
        Navigator.pop(context);
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(
            content: Text('Заметка успешно обновлена'),
            backgroundColor: Colors.green,
          ),
        );
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text('Ошибка при обновлении: $e'),
            backgroundColor: Colors.red,
          ),
        );
      }
    } finally {
      if (mounted) {
        setState(() => _isLoading = false);
      }
    }
  }
// Удаление заметки
  Future<void> _deleteNote(DocumentReference ref) async {
    final confirmed = await showDialog<bool>(
      context: context,
      builder: (context) => AlertDialog(
        title: const Text('Удалить заметку?'),
        content: const Text('Это действие нельзя отменить.'),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context, false),
            child: const Text('Отмена'),
          ),
          FilledButton(
            onPressed: () => Navigator.pop(context, true),
            style: FilledButton.styleFrom(backgroundColor: Colors.red),
            child: const Text('Удалить'),
          ),
        ],
      ),
    );

    if (confirmed == true) {
      try {
        await ref.delete();
        if (mounted) {
          ScaffoldMessenger.of(context).showSnackBar(
            const SnackBar(
              content: Text('Заметка удалена'),
              backgroundColor: Colors.green,
            ),
          );
        }
      } catch (e) {
        if (mounted) {
          ScaffoldMessenger.of(context).showSnackBar(
            SnackBar(
              content: Text('Ошибка при удалении: $e'),
              backgroundColor: Colors.red,
            ),
          );
        }
      }
    }
  }
```

**Краткий отчет:**

**- Создание и привязка Firebase-проекта была выполнена через CLI**

**- Были использованы следующие пакеты: package:flutter/material.dart, package:firebase_core/firebase_core.dart, package:cloud_firestore/cloud_firestore.dart, package:firebase_core/firebase_core.dart, package:flutter/foundation.dart**

**- Структура коллекции:**
    **notes**
        **noteId**
            **1) title: string**
            **2) content: string**
            **3) createdAt: timestamp**
            **4) updatedAt: timestamp**

**- Были использованы следующие правила безопасности (не подходят для продакшена, потому что имеют низкий уровень безопасности)**

```
// Firestore Security Rules (учебный режим!):
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      // Разрешить чтение/запись всем в рамках практики
      allow read, write: if true;
    }
  }
}
```

**- В ходе выполнения задания возникли проблемы с настройкой аутентификации. Импорт пакета package:firebase_auth/firebase_auth.dart и реализаци анонимного входа приводили к тому, что проект не запускался**

### Скриншоты ключевых экранов и базы данных

![](screenshot1.png)

![](screenshot2.png)

![](screenshot3.png)

![](screenshot4.png)

![](screenshot5.png)

![](screenshot6.png)

![](screenshot7.png)

![](screenshot8.png)

![](screenshot9.png)

![](screenshot10.png)

![](screenshot11.png)

![](screenshot12.png)
