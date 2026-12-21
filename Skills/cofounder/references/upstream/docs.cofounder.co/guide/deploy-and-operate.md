# Deploy and Operate

Source: https://docs.cofounder.co/guide/deploy-and-operate
Fetched from: https://docs.cofounder.co/llms-full.txt

**Description:** Work on a managed repository, publish an app, and check which revision is live.

Before editing, find the website in `resources_list`. Save its `resource_id`
for deployment. Follow `project.source.repository_resource_id` to the GitHub
repository and work in `project.source.folder`. Check that the checkout's
remote matches `deployment.repository_full_name` on the website and push to
that website's `deployment.production_branch`. If the source or branch is
missing or inconsistent, confirm the link before pushing.

Pass the GitHub `resource_id` from `project.source.repository_resource_id` to
`code_repository_get` to review open pull requests and the latest recorded deployment.
Use the same GitHub ID for credentials and branch rules.
