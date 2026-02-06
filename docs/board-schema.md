# Monday.com Board Schema

This document maps the Monday.com board structure used by the agent.
Update these mappings once your actual boards are configured.

## Instructors Board (`MONDAY_INSTRUCTORS_BOARD_ID`)

This board contains all instructors/teachers in the system.

| Column ID | Column Title (Hebrew) | Type | Description |
|---|---|---|---|
| `name` | שם מדריך | Text | Instructor full name |
| `phone` | טלפון | Phone | Instructor phone number (used for WhatsApp + identification) |
| `credentials` | הסמכות | Tags / Dropdown | List of certifications/projects the instructor is qualified for |
| `location` | כתובת | Location / Text | Instructor home address (for proximity ranking) |
| `availability` | זמינות | Status | Current availability status |
| `courses` | קורסים | Tags / Dropdown | Active courses the instructor teaches |
| `project_file_link` | קישור תיק פרויקט | Link | URL to the project documentation file |

> **Note:** Column IDs above are placeholders. Run the Monday.com API query
> `{ boards(ids: YOUR_BOARD_ID) { columns { id title type } } }` to get actual IDs.

## Operations Board (`MONDAY_OPERATIONS_BOARD_ID`)

This board tracks substitution assignments (the output of each replacement flow).

| Column ID | Column Title (Hebrew) | Type | Description |
|---|---|---|---|
| `name` | תיאור | Text | Description of the substitution event |
| `original_instructor` | מדריך מקורי | Text / Connect | The instructor who reported absence |
| `replacement_instructor` | מדריך מחליף | Text / Connect | The assigned replacement |
| `course` | קורס | Dropdown | Course name |
| `date` | תאריך | Date | Date of the substitution |
| `location` | מיקום | Location / Text | Course location |
| `status` | סטטוס | Status | Assignment status (Pending / Assigned / Completed) |
| `absence_reason` | סיבת היעדרות | Text | Reason provided by original instructor |

## Querying Boards

### Find instructor by phone number
```graphql
{
  boards(ids: INSTRUCTORS_BOARD_ID) {
    items_page(limit: 1, query_params: {
      rules: [{ column_id: "phone", compare_value: ["972XXXXXXXXX"] }]
    }) {
      items {
        id
        name
        column_values {
          id
          text
          value
        }
      }
    }
  }
}
```

### Get available instructors with specific credential
```graphql
{
  boards(ids: INSTRUCTORS_BOARD_ID) {
    items_page(query_params: {
      rules: [
        { column_id: "availability", compare_value: ["Available"] },
        { column_id: "credentials", compare_value: ["TARGET_CREDENTIAL"] }
      ]
    }) {
      items {
        id
        name
        column_values {
          id
          text
          value
        }
      }
    }
  }
}
```

### Create item on operations board
```graphql
mutation {
  create_item(
    board_id: OPERATIONS_BOARD_ID,
    item_name: "החלפה - [קורס] - [תאריך]",
    column_values: "{\"original_instructor\": \"...\", \"replacement_instructor\": \"...\", ...}"
  ) {
    id
  }
}
```
