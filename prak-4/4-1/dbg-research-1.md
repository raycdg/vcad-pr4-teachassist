# Результат исследования: Дублирование названий групп

## Проверенные гипотезы

### Гипотеза 1: Отсутствие валидации уникальности имени в контроллере
**Файл**: `backend/Api/Controllers/GroupsController.cs:41-57`

**Факты**:
- Метод `CreateGroup` сразу создаёт объект и сохраняет без проверки:
  ```csharp
  var group = new DomainGroup { Name = dto.Name, ... };
  _context.Groups.Add(group);
  await _context.SaveChangesAsync();
  ```
- Проверка `await _context.Groups.AnyAsync(g => g.Name == dto.Name)` **отсутствует**

**Вердикт**: **ПОДТВЕРЖДЕНА** — нет проверки уникальности имени перед созданием.

---

### Гипотеза 2: Frontend не обрабатывает ошибку уникальности
**Файл**: `frontend/src/stores/groups.js:25-36`

**Факты**:
- Код обрабатывает ошибки через catch:
  ```javascript
  } catch (err) {
    this.error = err.response?.data?.message || 'Failed to create group';
    throw err;
  }
  ```
- Явной обработки `status === 409` нет, но общий механизм обработки ошибок присутствует

**Вердикт**: **ОПРОВЕРГНУТА** — ошибка обрабатывается (хотя и неспецифично). Проблема в том, что сервер не возвращает ошибку.

---

### Гипотеза 3: Backend возвращает 201 Created до SaveChangesAsync
**Файл**: `backend/Api/Controllers/GroupsController.cs:53-56`

**Факты**:
- Код выполняется последовательно:
  1. `_context.Groups.Add(group)` (строка 53)
  2. `await _context.SaveChangesAsync()` (строка 54)
  3. `return CreatedAtAction(...)` (строка 56)
- `CreatedAtAction` вызывается **после** сохранения

**Вердикт**: **ОПРОВЕРГНУТА** — результат возвращается после сохранения. Если бы был уникальный индекс в БД, исключение бы вылетело при SaveChangesAsync.

---

## Итог

| # | Гипотеза | Файл | Статус |
|---|----------|------|--------|
| 1 | Нет валидации уникальности в контроллере | GroupsController.cs:41-57 | **ПОДТВЕРЖДЕНА** |
| 2 | Frontend не обрабатывает ошибку | groups.js:25-36 | ОПРОВЕРГНУТА |
| 3 | Backend возвращает до сохранения | GroupsController.cs:53-56 | ОПРОВЕРГНУТА |

**Корень проблемы**: В `GroupsController.CreateGroup` отсутствует проверка уникальности имени перед добавлением в БД. Сервер принимает любой запрос без валидации.

**Рекомендуемое исправление**: Добавить проверку уникальности в `GroupsController.CreateGroup`:
```csharp
if (await _context.Groups.AnyAsync(g => g.Name == dto.Name))
    return BadRequest(new { message = "Group with this name already exists." });
```
