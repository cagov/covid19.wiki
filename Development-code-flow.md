We are following the following procedures for code movement to production during development

- New branches are created from the production branch
- Branch names use the ticket/description pattern: CCG-1287/bug-event-tracking-prefixes 
- Mention the ticket number in commits, PRs or manually add the PR link to the ticket
- Merging to staging branch is not controlled, feel free to merge there at will without waiting for any approvals
- Merge to preproduction and run final tests before merging to production branch
- Open a PR to merge any code to production or preproduction
- Add all developers as reviewers to any PR so we can all keep track of what is going on, help and learn from each other
- Approvals are required before merging to either preproduction or production
- Merging downstream from production to preproduction or from either of those to staging can be done any time without approvals
- Automated end to end tests should run when PRs are opened, they should not run when code is merged. This helps vet code changes without slowing down content updates because editorial updates are direct merges to production branch, not PRs.
