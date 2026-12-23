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
- Use labels for additional topics.

## Progress and handoffs

Keep the goal, scope, acceptance criteria and accepted decisions in the issue body.
Use comments for significant findings, blockers and handoffs. Link existing evidence
instead of repeating a pull request or recording every action.

Before pausing or transferring work, leave a short comment that someone can use
without the original chat. State what was verified and where, link evidence the
team can access, identify remaining uncertainty or blockers, and give the next
concrete step. Distinguish local results from staging or production evidence.
Share only sanitized findings in public issues.

## Create an issue with GitHub CLI

Save the completed Markdown body in `issue.md`. Use `gh api` with `-f type=...`
to set the native type at creation. Choose `Feature`, `Bug`, `Task` or
`Investigation` from the table above. Adapt this backend example before running it.
Use `RedmanEXE` for Android and `MarkCesium` for backend and by default for iOS.
Omit the `assignees[]` argument for unassigned shared ideas in `SloukaApp/.github`.

```sh
repo=SloukaApp/backend
url=$(gh api --method POST "repos/$repo/issues" \
  -f title='Validate dictionary imports' \
  -F body=@issue.md \
  -f type=Task \
  -f 'assignees[]=MarkCesium' \
  --jq '.html_url') && echo "$url"
```

Add the new issue to Slouka Project #1. Use Backlog unless the user specifies
another status. If this step fails, reuse the issue URL when retrying.

```sh
item=$(gh project item-add 1 --owner SloukaApp --url "$url" --format json --jq '.id') &&
gh project item-edit --id "$item" \
  --project-id PVT_kwDOFJYr9c4Bw6Gh \
  --field-id PVTSSF_lADOFJYr9c4Bw6Ghzhu0gz4 \
  --single-select-option-id b51a6f87
```

Verify the type, assignees, relationships and project status after linking the issue.

```sh
gh api "repos/$repo/issues/${url##*/}" \
  --jq '{type: .type.name, assignees: [.assignees[].login], parent: .parent_issue_url, children: .sub_issues_summary.total}'
gh project item-list 1 --owner SloukaApp --limit 500 --format json \
  --jq ".items[] | select(.id == \"$item\") | {title, status}"
```

## Break down the work

- Put shared product rules and end-to-end outcomes in a parent issue in SloukaApp/.github for work spanning repositories.
- File implementation issues in the affected repositories. Link them as sub-issues and describe component-specific requirements without repeating the parent.
- Standalone work in one repository can have no parent. Aim for one independently reviewable PR per implementation issue.
- Record actual blockers with GitHub issue dependencies. A parent link alone does not imply execution order.
- The team shares verification. Include checks in acceptance criteria. Create a separate testing task only for independently scoped work.
