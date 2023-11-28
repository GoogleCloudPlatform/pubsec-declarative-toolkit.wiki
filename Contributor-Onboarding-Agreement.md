See Issue ID tracking:  https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/issues/716

# Contributor Onboarding Agreement 
- Note: 20231125 - _this is a collaborative creation of the COA with the entire PDT team - being edited on the fly for the remainder of 2023_
- TBD - procedures for repo contributors to follow when working with the public repository code
- TBD - legal review for Day 2 support text



## COA 2: Pull Request Recommendations
- Have a github issue ID ready and link to it from the PR - describing the units of work for multi-PR work items
- Add the entire team for review discussion, visibility and coverage.  An example is here https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/pull/636
- Try not to merge the PR as soon as the minimum 2 reviewers have approved the PR - leave it open enough for several of the reviewers to comment on the PR
- Try to test the PR on a running landing zone and optionally for specific cases on a new landing zone optionally in a clean GCP organization
- For script changes both in the sh/bash scripts and snippets of scripts in readme.md files - fully test out the script to avoid runtime/syntax errors
- Optionally post some evidence of script execution and LZ deployment (we are still pending a full pipeline CD deployment)
- Add commit links to other PRs' and issues.  Issue ids in the text and header like "description - #568 " above in PR 636 via the commits in the PRs
<img width="1423" alt="Screenshot 2023-11-27 at 2 58 19 PM" src="https://github.com/GoogleCloudPlatform/pubsec-declarative-toolkit/assets/94715080/24aba79e-6964-4f8d-8b79-cdbb36783490">
- For PRs that you would like to keep un-merged beyond the minimum 2 approvals - maybe due to a larger community review - put a comment like the following in the PR to not automatically merge it once 2 approvals come in
- - "please keep this PR unmerged for the next 24 to allow for broader review"

### Linting
- The strict linting is a bit of an issue - you can add the same actions to your fork if required but usually I just fix them during the PR. I find keeping the PR as a draft until you have resolved all LINT rules can be better - then when you flip your PR it is ready to be reviewed/merged