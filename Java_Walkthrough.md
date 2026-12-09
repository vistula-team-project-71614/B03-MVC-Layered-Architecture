# Java CRUD walkthrough

These are explanatory excerpts. The controller method bodies assume a Spring MVC application, and the repository interface leaves storage to an adapter. Use them with slides 15–24.

## Data and dependencies

The incoming form carries a title. The application preserves the identity and status of existing tasks during edits. The view and API can share the summary, a small output DTO. Here a null identifier represents a task that has yet to be stored.

```java
import java.util.Optional;

record TaskForm(String title) {}

enum Status { OPEN, DONE }

record Task(Long id, String title, Status status) {
    static Task open(String title) {
        return new Task(null, title, Status.OPEN);
    }

    Task withTitle(String newTitle) {
        return new Task(id, newTitle, status);
    }
}

record TaskSummary(long id, String title, Status status) {
    static TaskSummary from(Task task) {
        return new TaskSummary(task.id(), task.title(), task.status());
    }
}

interface TaskRepository {
    Task save(Task task);
    Optional<Task> findById(long id);
    void delete(Task task);
}
```

The adapter assigns an ID on creation and saves updates under their existing ID. An absent task produces an empty Optional. Callers map that outcome based on the operation.

## Shared use cases

```java
final class TaskService {
    private final TaskRepository tasks;

    TaskService(TaskRepository tasks) {
        this.tasks = tasks;
    }

    TaskSummary create(String title) {
        Task saved = tasks.save(Task.open(checkedTitle(title)));
        return TaskSummary.from(saved);
    }

    TaskSummary get(long id) {
        return TaskSummary.from(requireTask(id));
    }

    TaskSummary rename(long id, String title) {
        String checked = checkedTitle(title);
        Task updated = requireTask(id).withTitle(checked);
        return TaskSummary.from(tasks.save(updated));
    }

    void remove(long id) {
        tasks.delete(requireTask(id));
    }

    private Task requireTask(long id) {
        return tasks.findById(id).orElseThrow(() -> new TaskNotFound(id));
    }

    private String checkedTitle(String title) {
        if (title == null || title.isBlank()) {
            throw new InvalidTask("Enter a title");
        }
        return title.strip();
    }
}

final class InvalidTask extends RuntimeException {
    InvalidTask(String message) {
        super(message);
    }
}

final class TaskNotFound extends RuntimeException {
    TaskNotFound(long id) {
        super("Task " + id + " does not exist");
    }
}
```

The service controls the task operation. A missing record and an invalid title are application outcomes. Neither exception depends on the Servlet API. These snippets focus on behavior under a single request.

## Read and create with Spring MVC

Assume a class annotated with `@Controller` receives `TaskService` through its constructor. The first method sends task data to an HTML view. The second method shows the successful save path. In a complete controller, a handler can catch `InvalidTask` and return the form with its error.

```java
@GetMapping("/tasks/{id}")
String detail(@PathVariable("id") long id, Model model) {
    model.addAttribute("task", service.get(id));
    return "tasks/detail";
}

@PostMapping("/tasks")
String create(@ModelAttribute TaskForm form) {
    TaskSummary saved = service.create(form.title());
    return "redirect:/tasks/" + saved.id();
}
```

```html
<span th:text="${task.title}">Example task</span>
```

A JSON controller can use the same service. This abbreviated example specifies a relative Location header within the same application.

```java
@PostMapping("/api/tasks")
ResponseEntity<TaskSummary> create(@RequestBody TaskForm input) {
    TaskSummary saved = service.create(input.title());
    URI location = URI.create("/api/tasks/" + saved.id());
    return ResponseEntity.created(location).body(saved);
}
```

## Before the refactoring

A single controller method combines input handling, a title rule, the initial state, the persistence call and a redirect.

```java
@PostMapping("/tasks")
String create(@ModelAttribute TaskForm form) {
    String title = form.title();
    if (title == null || title.isBlank()) {
        throw new InvalidTask("Enter a title");
    }
    Task saved = tasks.save(Task.open(title.strip()));
    return "redirect:/tasks/" + saved.id();
}
```

The service version gives both controllers one create operation. To compare the versions, reason through a valid title, a title with only spaces, and a title with leading and trailing spaces. Ask which version makes it easier to keep a second endpoint consistent.

## CRUD and HTTP semantics

| Example request | Flow | Response on success |
|---|---|---|
| `POST /api/tasks` | create, save | 201 and a Location header |
| `GET /api/tasks/23` | get, findById | 200 and a task summary |
| `PUT /api/tasks/23` with `{"title":"Updated notes"}` | rename, findById, save | 200 and an updated summary |
| `DELETE /api/tasks/23` | remove, findById, delete | 204 with no body |

In this example, the title is the complete writable representation for an update. Identity and status belong to the server. An HTML site can use POST for its edit form and redirect after success. A 303 with Location explicitly requests a follow-up GET in this scenario.
