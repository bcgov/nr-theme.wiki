Please note: there is no need to change the version in the package.json file

## **1. Create a pull request for your changes**
The first step is to create a pull request and merge it to main for your changes. We use [Release Please](https://github.com/marketplace/actions/release-please-action) for release management, so all the pull request name needs to follow the [naming convention](https://www.conventionalcommits.org/en/v1.0.0/#specification). For example: "fix: #8 fix landing page style".

## **2. Create a Release**

The second step is to create a new release for a new version. We use [Release Please](https://github.com/marketplace/actions/release-please-action) to create releases. This is a [GitHub action](https://github.com/bcgov/nr-forests-access-management/blob/main/.github/workflows/release-please.yml) that monitors the changes to the repository and maintains a Pull Request. The Pull Request that is maintained by Release Please keeps a tidy list of the changes since the last release.

Once you merged your pull request to main in step 1, release please will automatically create a pull request to monitor the changes from the last version. Merge that Release Please pull request to main to create a new release.

## **3. Trigger the Publish to npm Registry Github Action**

Once the release please pipeline run finished, and a new release tag is created. Go to the GitHub action "Publish to npm Registry", trigger the action from the latest tag (this action only works with GitHub version tag), it will automatically publish the npm package for the latest version.


### **Important Note:**
The `NODE_AUTH_TOKEN` token expires on June 4, 2026. The following members are able to login to the [npm registry](https://www.npmjs.com/settings/bcgov-nr/) and generate a new token. Click on the `Access token` -> `Generate New token`
<img width="1705" height="788" alt="Screenshot 2026-03-06 at 3 44 43 PM" src="https://github.com/user-attachments/assets/446bebb0-04eb-4a6f-a16b-05a7c510da60" />

<img width="3428" height="918" alt="image" src="https://github.com/user-attachments/assets/16fd037b-81d0-40d1-aa3d-5e6a4f1ce0e5" />

<img width="933" height="879" alt="Screenshot 2026-03-06 at 3 47 08 PM" src="https://github.com/user-attachments/assets/93f34021-65f5-4e6f-8323-db2008396fc7" />
