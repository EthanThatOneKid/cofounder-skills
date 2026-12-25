# Deploy and Operate

Source: https://docs.cofounder.co/guide/deploy-and-operate
Fetched from: https://docs.cofounder.co/llms-full.txt

**Description:** Work on a managed repository, publish an app, and check which revision is live.

Before editing, find the website with `projects_list` and read it with
`projects_get`. If no website matches, call `resources_list` and retry
`projects_list` before stopping. Save its `resource_id` for deployment. Follow
`source.repository_resource_id` to the GitHub repository and work in
`source.folder`. Check that the checkout's remote matches
`source.repository_full_name` and push to the website's `web.release_branch`.
If the source or release branch is missing or inconsistent, confirm the link
before pushing.

Pass the GitHub `resource_id` from `source.repository_resource_id` to
`code_repository_get` to review open pull requests and the latest recorded deployment.
Use the same GitHub ID for credentials and branch rules.
