# Slouka issue conventions

Use these conventions when creating or updating issues across SloukaApp.

## Choose a type

Read the matching Markdown template in [.github/ISSUE_TEMPLATE](.github/ISSUE_TEMPLATE/).
Choose the native GitHub issue type by the intended outcome at any level of the hierarchy.

| Type | Template | Outcome |
| --- | --- | --- |
| Feature | [feature.md](.github/ISSUE_TEMPLATE/feature.md) | New or changed product or component behavior |
| Bug | [bug.md](.github/ISSUE_TEMPLATE/bug.md) | Corrected behavior with a regression check |
| Task | [task.md](.github/ISSUE_TEMPLATE/task.md) | A verifiable technical, maintenance or testing result |
| Investigation | [investigation.md](.github/ISSUE_TEMPLATE/investigation.md) | Evidence, conclusions and a recommended next step |

## Write the issue

- Search open and closed SloukaApp issues for duplicates first.
- Write titles and bodies in concise English. Start the title with an action verb. Omit type, repository and priority prefixes.
- Fill in the template before publishing. Omit the YAML header, comments, placeholders and empty sections from the body.
- A feature idea in Backlog can start with just a goal. Before implementation, specify observable acceptance criteria and relevant constraints.
- Distinguish confirmed facts from hypotheses and proposed solutions. Keep accepted decisions in the body.
- Keep secrets, personal data and internal details out of public issues.
- Set and verify the native issue type explicitly when using the API. Use labels for additional topics.

## Break down the work

- Put shared product rules and end-to-end outcomes in a parent issue in SloukaApp/.github for work spanning repositories.
- File implementation issues in the affected repositories. Link them as sub-issues and describe component-specific requirements without repeating the parent.
- Standalone work in one repository can have no parent. Aim for one independently reviewable PR per implementation issue.
- Record actual blockers with GitHub issue dependencies. A parent link alone does not imply execution order.
- The team shares verification. Include checks in acceptance criteria. Create a separate testing task only for independently scoped work.
