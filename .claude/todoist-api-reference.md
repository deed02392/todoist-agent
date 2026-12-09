# Todoist API v1 Reference

This is a comprehensive reference for the Todoist API v1, extracted from the official Python SDK.

---

# Quick Reference (HTTPie)

**READ THIS SECTION FIRST before making any API call.**

All commands require sourcing the environment first:
```bash
source /Users/george/Code/Personal/todoist-agent/.envrc
```

## Get Projects (do this first when creating tasks!)
```bash
http GET "https://api.todoist.com/api/v1/projects" -A bearer -a "$TODOIST_API_TOKEN"
```

## Filter Tasks
```bash
# Today's tasks
http GET "https://api.todoist.com/api/v1/tasks/filter" query=="today" -A bearer -a "$TODOIST_API_TOKEN"

# Overdue tasks
http GET "https://api.todoist.com/api/v1/tasks/filter" query=="overdue" -A bearer -a "$TODOIST_API_TOKEN"

# Today OR overdue (most useful)
http GET "https://api.todoist.com/api/v1/tasks/filter" query=="today | overdue" -A bearer -a "$TODOIST_API_TOKEN"
```

## Create Task (with project_id)
```bash
http POST "https://api.todoist.com/api/v1/tasks" -A bearer -a "$TODOIST_API_TOKEN" \
  content="Task description" \
  project_id="<project_id>" \
  due_string="today"
```

## Move Task to Different Project
```bash
http POST "https://api.todoist.com/api/v1/tasks/<task_id>/move" -A bearer -a "$TODOIST_API_TOKEN" \
  project_id="<new_project_id>"
```

## Complete Task
```bash
http POST "https://api.todoist.com/api/v1/tasks/<task_id>/close" -A bearer -a "$TODOIST_API_TOKEN"
```

## Update Task
```bash
http POST "https://api.todoist.com/api/v1/tasks/<task_id>" -A bearer -a "$TODOIST_API_TOKEN" \
  content="Updated content" \
  priority:=2
```

---

## Base URL
```
https://api.todoist.com/api/v1/
```

## Authentication
All requests require a Bearer token in the Authorization header:
```
Authorization: Bearer {token}
```

## Rate Limits
- Maximum 1000 requests per user per 15-minute window
- 1 MiB HTTP request body limit
- 15-second processing timeout per request

---

# Data Models

## Project
```python
id: str                    # Unique project ID
name: str                  # Project name
description: str           # Project description
order: int                 # Order in project list
color: str                 # Color name (see Colors below)
is_collapsed: bool         # Whether collapsed in UI
is_shared: bool            # Whether shared with others
is_favorite: bool          # Whether marked as favorite
is_archived: bool          # Whether archived
can_assign_tasks: bool     # Whether tasks can be assigned
view_style: str            # "list", "board", or "calendar"
created_at: datetime       # Creation timestamp
updated_at: datetime       # Last update timestamp
parent_id: str | None      # Parent project ID (for nested projects)
is_inbox_project: bool     # Whether this is the Inbox
workspace_id: str | None   # Workspace ID (if in workspace)
folder_id: str | None      # Folder ID (if in folder)
```

## Task
```python
id: str                    # Unique task ID
content: str               # Task title/content (max 500 chars)
description: str           # Task description (max 16383 chars)
project_id: str            # Project the task belongs to
section_id: str | None     # Section within project
parent_id: str | None      # Parent task ID (for subtasks)
labels: list[str] | None   # List of label names
priority: int              # 1 (normal) to 4 (urgent)
due: Due | None            # Due date info
deadline: Deadline | None  # Deadline info
duration: Duration | None  # Estimated duration
is_collapsed: bool         # Whether subtasks are collapsed
order: int                 # Order within section/project
assignee_id: str | None    # Assigned user ID
assigner_id: str | None    # User who assigned
completed_at: datetime | None  # Completion timestamp (None if active)
creator_id: str            # User who created the task
created_at: datetime       # Creation timestamp
updated_at: datetime       # Last update timestamp
```

## Due
```python
date: str                  # Date in YYYY-MM-DD or datetime format
string: str                # Human-readable string (e.g., "tomorrow")
lang: str                  # Language code (default "en")
is_recurring: bool         # Whether it's a recurring task
timezone: str | None       # Timezone for datetime dues
```

## Deadline
```python
date: str                  # Date in YYYY-MM-DD format
lang: str                  # Language code (default "en")
```

## Duration
```python
amount: int                # Duration amount
unit: str                  # "minute" or "day"
```

## Section
```python
id: str                    # Unique section ID
name: str                  # Section name (max 2048 chars)
project_id: str            # Parent project ID
is_collapsed: bool         # Whether collapsed in UI
order: int                 # Order within project
```

## Label
```python
id: str                    # Unique label ID
name: str                  # Label name (max 60 chars)
color: str                 # Color name
order: int                 # Order in label list
is_favorite: bool          # Whether marked as favorite
```

## Comment
```python
id: str                    # Unique comment ID
content: str               # Comment text (max 15000 chars, supports Markdown)
poster_id: str             # User who posted
posted_at: datetime        # When posted
task_id: str | None        # Task ID (if task comment)
project_id: str | None     # Project ID (if project comment)
attachment: Attachment | None  # File attachment
```

## Attachment
```python
resource_type: str | None
file_name: str | None
file_size: int | None
file_type: str | None
file_url: str | None
file_duration: int | None
upload_state: str | None
image: str | None
image_width: int | None
image_height: int | None
url: str | None
title: str | None
```

## Collaborator
```python
id: str                    # User ID
email: str                 # User email
name: str                  # User name
```

---

# Colors

Valid color values:
- `berry_red`, `red`, `orange`, `yellow`
- `olive_green`, `lime_green`, `green`, `mint_green`
- `teal`, `sky_blue`, `light_blue`, `blue`
- `grape`, `violet`, `lavender`, `magenta`
- `salmon`, `charcoal`, `grey`, `taupe`

---

# API Endpoints

## Tasks

### Get a Task
```
GET /tasks/{task_id}
```

### Get All Tasks (Paginated)
```
GET /tasks
```
Parameters:
- `project_id` (optional): Filter by project
- `section_id` (optional): Filter by section
- `parent_id` (optional): Filter by parent task
- `label` (optional): Filter by label name
- `ids` (optional): Comma-separated list of task IDs
- `limit` (optional): 1-200, tasks per page

### Filter Tasks
```
GET /tasks/filter
```
Parameters:
- `query` (optional): Todoist filter query (max 1024 chars)
- `lang` (optional): Language code
- `limit` (optional): 1-200

### Create a Task
```
POST /tasks
```
Body:
```json
{
  "content": "Task title",           // Required, max 500 chars
  "description": "Details",          // Optional, max 16383 chars
  "project_id": "project_id",        // Optional
  "section_id": "section_id",        // Optional
  "parent_id": "parent_id",          // Optional (for subtasks)
  "labels": ["label1", "label2"],    // Optional
  "priority": 4,                     // 1-4, 4 is highest
  "due_string": "tomorrow at 2pm",   // Natural language
  "due_date": "2024-01-15",          // YYYY-MM-DD
  "due_datetime": "2024-01-15T14:00:00Z",  // RFC3339
  "due_lang": "en",                  // Language for parsing
  "assignee_id": "user_id",          // Optional
  "order": 1,                        // Optional
  "auto_reminder": true,             // Optional
  "auto_parse_labels": true,         // Optional
  "duration": 30,                    // Optional
  "duration_unit": "minute",         // "minute" or "day"
  "deadline_date": "2024-01-20",     // Optional
  "deadline_lang": "en"              // Optional
}
```

### Quick Add Task
```
POST /tasks/quick
```
Body:
```json
{
  "text": "Buy milk #Shopping @groceries tomorrow p1",
  "meta": true,
  "note": "Optional note",
  "reminder": "10am",
  "auto_reminder": true
}
```

### Update a Task
```
POST /tasks/{task_id}
```
Body: Same fields as create (all optional)

### Complete a Task
```
POST /tasks/{task_id}/close
```
For recurring tasks, schedules next occurrence. For non-recurring, marks as completed.

### Uncomplete a Task
```
POST /tasks/{task_id}/reopen
```

### Move a Task
```
POST /tasks/{task_id}/move
```
Body (at least one required):
```json
{
  "project_id": "new_project_id",
  "section_id": "new_section_id",
  "parent_id": "new_parent_id"
}
```
Priority: project_id > section_id > parent_id

### Delete a Task
```
DELETE /tasks/{task_id}
```

### Get Completed Tasks by Due Date
```
GET /tasks/completed/by_due_date
```
Parameters:
- `since`: Start datetime (required)
- `until`: End datetime (required, max 6 weeks range)
- `workspace_id`, `project_id`, `section_id`, `parent_id`: Filters
- `filter_query`, `filter_lang`: Query filter
- `limit`: 1-200

### Get Completed Tasks by Completion Date
```
GET /tasks/completed/by_completion_date
```
Parameters:
- `since`: Start datetime (required)
- `until`: End datetime (required, max 3 months range)
- `workspace_id`, `filter_query`, `filter_lang`: Filters
- `limit`: 1-200

---

## Projects

### Get a Project
```
GET /projects/{project_id}
```

### Get All Projects (Paginated)
```
GET /projects
```
Parameters:
- `limit` (optional): 1-200

### Search Projects
```
GET /projects/search
```
Parameters:
- `query`: Search string (required, max 1024 chars)
- `limit` (optional): 1-200

### Create a Project
```
POST /projects
```
Body:
```json
{
  "name": "Project Name",            // Required, max 120 chars
  "description": "Description",      // Optional, max 16383 chars
  "parent_id": "parent_project_id",  // Optional
  "color": "blue",                   // Optional
  "is_favorite": false,              // Optional
  "view_style": "list"               // "list", "board", or "calendar"
}
```

### Update a Project
```
POST /projects/{project_id}
```
Body: Same fields as create (all optional)

### Archive a Project
```
POST /projects/{project_id}/archive
```

### Unarchive a Project
```
POST /projects/{project_id}/unarchive
```

### Delete a Project
```
DELETE /projects/{project_id}
```
Deletes all nested sections and tasks.

### Get Project Collaborators
```
GET /projects/{project_id}/collaborators
```
Parameters:
- `limit` (optional): 1-200

---

## Sections

### Get a Section
```
GET /sections/{section_id}
```

### Get All Sections (Paginated)
```
GET /sections
```
Parameters:
- `project_id` (optional): Filter by project
- `limit` (optional): 1-200

### Search Sections
```
GET /sections/search
```
Parameters:
- `query`: Search string (required, max 1024 chars)
- `project_id` (optional): Filter by project
- `limit` (optional): 1-200

### Create a Section
```
POST /sections
```
Body:
```json
{
  "name": "Section Name",    // Required, max 2048 chars
  "project_id": "proj_id",   // Required
  "order": 1                 // Optional
}
```

### Update a Section
```
POST /sections/{section_id}
```
Body:
```json
{
  "name": "New Name"         // Required, max 2048 chars
}
```

### Delete a Section
```
DELETE /sections/{section_id}
```
Deletes all tasks within the section.

---

## Labels

### Get a Label
```
GET /labels/{label_id}
```

### Get All Labels (Paginated)
```
GET /labels
```
Parameters:
- `limit` (optional): 1-200

### Search Labels
```
GET /labels/search
```
Parameters:
- `query`: Search string (required, max 1024 chars)
- `limit` (optional): 1-200

### Create a Label
```
POST /labels
```
Body:
```json
{
  "name": "Label Name",      // Required, max 60 chars
  "color": "red",            // Optional
  "item_order": 1,           // Optional
  "is_favorite": false       // Optional
}
```

### Update a Label
```
POST /labels/{label_id}
```
Body: Same fields as create (all optional)

### Delete a Label
```
DELETE /labels/{label_id}
```

### Get Shared Labels
```
GET /labels/shared
```
Parameters:
- `omit_personal` (optional): Boolean to exclude personal labels
- `limit` (optional): 1-200

### Rename Shared Label
```
POST /labels/shared/rename
```
Query: `name={old_name}`
Body: `{"new_name": "New Label Name"}`

### Remove Shared Label
```
POST /labels/shared/remove
```
Body: `{"name": "Label to Remove"}`

---

## Comments

### Get a Comment
```
GET /comments/{comment_id}
```

### Get Comments (Paginated)
```
GET /comments
```
Parameters (one required):
- `project_id`: Get project comments
- `task_id`: Get task comments
- `limit` (optional): 1-200

### Create a Comment
```
POST /comments
```
Body:
```json
{
  "content": "Comment text",         // Required, max 15000 chars, supports Markdown
  "task_id": "task_id",              // Required (or project_id)
  "project_id": "project_id",        // Required (or task_id)
  "attachment": {                    // Optional
    "file_url": "https://...",
    "file_type": "image/png",
    "file_name": "screenshot.png"
  },
  "uids_to_notify": ["user_id"]      // Optional
}
```

### Update a Comment
```
POST /comments/{comment_id}
```
Body:
```json
{
  "content": "Updated text"          // Required, max 15000 chars
}
```

### Delete a Comment
```
DELETE /comments/{comment_id}
```

---

# Pagination

All list endpoints return paginated results with cursor-based pagination:

```json
{
  "results": [...],
  "next_cursor": "cursor_string_or_null"
}
```

To get the next page, include `cursor={next_cursor}` in your request. When `next_cursor` is null, there are no more pages.

---

# Priority Values

- `1` = Normal (default)
- `2` = Medium
- `3` = High
- `4` = Urgent (highest)

---

# Common Patterns

## Moving a Task to a Different Project
```python
api.move_task(task_id="123", project_id="456")
```

## Creating a Task with a Due Date
```python
api.add_task(
    content="Buy groceries",
    due_string="tomorrow at 5pm",
    priority=2
)
```

## Filtering Tasks
```python
# Get all tasks due today
tasks = api.filter_tasks(query="today")

# Get all tasks with a specific label
tasks = api.get_tasks(label="urgent")

# Get tasks in a specific project
tasks = api.get_tasks(project_id="project_id")
```

## Working with the Inbox
The Inbox is a special project with `is_inbox_project=True`. To get inbox tasks:
1. Get all projects
2. Find the one with `is_inbox_project=True`
3. Filter tasks by that project_id

---

# Error Handling

HTTP Status Codes:
- `200` - Success
- `204` - Success (no content)
- `400` - Bad request (invalid parameters)
- `401` - Unauthorized (invalid token)
- `403` - Forbidden (no access)
- `404` - Not found
- `429` - Rate limited
- `500` - Server error

---

# Python SDK Usage

```python
from todoist_api_python.api import TodoistAPI

api = TodoistAPI("your_api_token")

# Get tasks
for page in api.get_tasks(project_id="123"):
    for task in page:
        print(task.content)

# Create a task
task = api.add_task(
    content="New task",
    project_id="123",
    due_string="tomorrow"
)

# Complete a task
api.complete_task(task.id)

# Move a task to a different project
api.move_task(task_id="task_id", project_id="new_project_id")
```
