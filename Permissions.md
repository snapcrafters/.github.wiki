With advanced automation and bots setup, it's important that the repository and store permissions are set correctly. Our snaps have a large userbase, so we have a large responsibility to keep everything protected. Employing least-privileges principles is an important part of that.

## General idea

* Snapcrafter Administrators have full privileges, both on GitHub and in the Snap store.
* All other contributors should have the least amount of privileges possible to do their job efficiently and unimpeded.

This means that, once automation is setup so that regular snapcrafters can direct everything from GitHub, only the administrators need access to the store.

## Collaborators and teams

Add the following users and teams to the repository. **All other users and teams should be removed.**

| User/Team            | Permission |
|----------------------|------------|
| Administrators       | Admin      |
| Reviewers            | Write      |
| Snapcrafters Bot     | Write      |


![image](https://github.com/snapcrafters/.github/assets/1492981/0343ba09-b5c0-42ed-a18b-7d3251923127)

## Branches (Branch protection rules)

Create a branch protection rule applying to all branches.

![image](https://github.com/snapcrafters/.github/assets/1492981/e2966b88-3680-46ca-ac4f-f6cef8335a38)

Set the following permissions on that rule.

* :ballot_box_with_check: Require a pull request before mergins
  * :ballot_box_with_check: Require approvals
  * :ballot_box_with_check: Dismiss stale pull request approvals when new commits are pushed
  * :ballot_box_with_check: Allow specified actors to bypass required pull requests
    * `snapcrafters-bot`
* :ballot_box_with_check: Restrict who can push to matchin branches
  * :ballot_box_with_check: Restrict pushed that create matching branches

See the below screenshot for an example.

![image](https://github.com/snapcrafters/.github/assets/1492981/42360dcf-3c15-49ed-807e-b11219dd89a5)

The reasoning behind it. Creating new branches is a common way to [steal repository secrets and gain unauthorized access](https://medium.com/cider-sec/bypassing-required-reviews-using-github-actions-6e1b29135cc7) to a repository. We locked this down specifically to prevent such attacks. We also use an Environment locked to the `candidate` branch as a second layer of defense against stealing these secrets.

Permissions and security for GitHub actions and Secrets is quite difficult to get right, and it's made worse by

* having a bot that is permitted to push directly to the repo without any checks
* having a large and diverse group of people with write access to all repos

These permissions are hard to get right, and GitHub actions has already had a number of vulnerabilities in its lifetime. We want to avoid such a vulnerability giving people access to our large userbase.

## Environments

The secrets used by the GitHub actions are stored in an Environment, in order to add a second layer of protection.




