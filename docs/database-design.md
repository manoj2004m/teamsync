# TeamSync — Database Design

## The seven planned collections

1. **Users** — account identity and profile information. Example fields: `_id`, `name`, `email`, `passwordHash`, `avatar`, `createdAt`.
2. **Teams** — team name, description, owner, and membership list. Example fields: `_id`, `name`, `description`, `owner`, `members[]`, `createdAt`. Each member entry contains `user` and that user's `role` in this team.
3. **Projects** — workspaces belonging to a team. Example fields: `_id`, `team`, `name`, `description`, `startDate`, `dueDate`, `createdBy`, `createdAt`.
4. **Tasks** — pieces of work inside a project. Example fields: `_id`, `project`, `title`, `description`, `assignedTo`, `createdBy`, `status`, `priority`, `dueDate`, `createdAt`, `updatedAt`.
5. **Comments** — discussion attached to a task. Example fields: `_id`, `task`, `author`, `body`, `createdAt`.
6. **Notifications** — messages for a particular user. Example fields: `_id`, `recipient`, `type`, `message`, `relatedTask`, `readAt`, `createdAt`.
7. **Activities** — an audit trail of important actions. Example fields: `_id`, `team`, `project`, `task`, `actor`, `action`, `details`, `createdAt`.

## Relationship overview

- One User can own multiple Teams.
- A Team has multiple member entries; each entry references one User and stores that person's role within that specific Team.
- One Team can contain multiple Projects.
- One Project can contain multiple Tasks.
- One Task can have multiple Comments.
- A User can write many Comments, receive many Notifications, and perform many Activities.
- A Task can be referenced by many Notifications and Activities.
- Activities may refer to a Team, Project, or Task depending on the action.

See `database-relationships.png` for the relationship diagram. See `screen-sketches.png` for rough Login, Dashboard, and Kanban screen layouts.

## Design questions

### 1. Why is a member's role stored in the Team membership list instead of on the User?

A person's permission can differ from one team to another. For example, the same person might be an owner in their own team, a project lead in another team, and a regular member in a third team. If `role` lived only on the User document, it would incorrectly give that person one global role everywhere. Keeping the role beside the user's reference in each Team makes it a team-specific permission.

The User document should hold account-wide details. The Team document should hold that user's membership and permissions for that team.

### 2. Why should Project progress not be stored as a manually maintained field?

Project progress can be calculated from the statuses of its tasks. For example, if 6 out of 10 tasks are completed, progress is 60%. Saving a separate progress number creates two sources of truth: task statuses and the project progress field. If a task changes but the number is not updated, the dashboard can show an incorrect result.

For the first version, calculate progress from the project's tasks when needed. If performance later requires caching a summary, update it reliably whenever task status changes and treat it as derived data.

### 3. What should happen to tasks assigned to a user who is removed from a team?

My proposed approach is to keep the tasks rather than delete them, because the team still needs the work record and its history. When a member is removed, their open tasks should become unassigned (`assignedTo: null`) and appear in an admin/lead review list for reassignment. Completed tasks can retain their historical assignee reference for audit purposes, even if that user is no longer an active member. The system should record the removal and any unassignment in the Activities collection.

Before allowing removal, the interface could show the member's open tasks and ask the owner or admin to confirm how to handle them. This avoids silently losing responsibility for unfinished work.

## Notes and assumptions

- `members` is an embedded array in Teams; each entry references a User and stores a team-scoped role.
- `assignedTo` in Tasks references a User. The backend must verify that the assignee is an active member of the task's team.
- Comments and Activities are separate collections so task discussions and audit history can grow independently.
- Passwords are stored only as secure hashes, never as plain text.
- Access checks must be enforced by the backend, not only by hiding buttons in React.
