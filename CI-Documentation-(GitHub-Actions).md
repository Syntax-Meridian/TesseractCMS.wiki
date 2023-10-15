**Steps**
## Basic workflow diagram

<img width="1083" alt="image" src="https://github.com/Syntax-Meridian/TesseractCMS/assets/6505932/87ac75dd-26bf-4a05-b03a-cd93f94ffcaf">

## Create workflow
- Create workflow from Github `Actions` tab.
   - Choose the workflow from there to configure or Create your own by specifying the workflow name.
   - <img width="623" alt="image" src="https://github.com/Syntax-Meridian/TesseractCMS/assets/6505932/9f861982-4776-4e64-8d38-498578e7da8c">
   - If you would like to create from the code, please make sure to create yml file in the `.github/workflows/test.yml`. Please check you have the right permissions to push the workflow. If not, please create the PAT by choosing the below options mentioned in the screenshot.
   - <img width="586" alt="image" src="https://github.com/Syntax-Meridian/TesseractCMS/assets/6505932/eaf47047-6c00-41e3-9fcc-c4284b358afd">

## Example yaml
- Below is the workflow yml file for reference.
```
name: Test and Build App
on: 
    pull_request: # By default, a workflow only runs when a pull_request event's activity type is opened, synchronize, or reopened.
    workflow_dispatch: # It allows to re-run jobs manually.
    push:
        branches:
            - main
        paths-ignore:
            - '.github/workflows/*'
jobs:
    lint:
        runs-on: ubuntu-latest # Ubuntu runner
        steps:
            - name: Get code
              uses: actions/checkout@v3
            - name: Install dependencies
              run: npm ci
            - name: Lint
              run: npm run lint
    test:
        needs: lint # Depends on the `lint` job. So it runs only after the successful completion of `lint` job.
        runs-on: ubuntu-latest # Ubuntu runner
        steps:
            - name: Get code
              uses: actions/checkout@v3
            - name: Install dependencies
              run: npm ci
            - name: Test code
              run: npm run test:unit
    build:
        needs: test # Depends on the `test` job. So it runs only after the successful completion of `test` job.
        runs-on: ubuntu-latest # Ubuntu runner 
        steps:
            - name: Get code
              uses: actions/checkout@v3
            - name: Install dependencies
              run: npm ci
            - name: Build website
              run: npm run build
            - name: Upload artifacts
              uses: actions/upload-artifact@v3
              with:
                name: my-artifact # The name that can be used to identify the actions in another job.
                path: dist
```

- ## References on each topic
  * [Events/Triggers](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)
  * [Workflow syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#onpushpull_requestpull_request_targetpathspaths-ignore)
  * [Github hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners/about-github-hosted-runners)
  * [Contexts](https://docs.github.com/en/actions/learn-github-actions/contexts)
  * [Expressions](https://docs.github.com/en/actions/learn-github-actions/expressions). Example: `toJSON(value)`
  * [Github actions](https://github.com/actions/checkout). This helps to pull the code inside container
  * [Actions marketplace](https://github.com/actions/checkout)
  * [List of all actions](https://github.com/marketplace?category=&query=&type=actions&verification=)
  * [Node](https://github.com/actions/setup-node). Technically, we do not need to specify explicitly
  * [Skip workflow](https://docs.github.com/en/actions/managing-workflow-runs/skipping-workflow-runs)
  * [Upload artifact](https://github.com/actions/upload-artifact). We are able to download code zip file after workflow ran successfully
  * [Download artifact](https://github.com/actions/download-artifact). We can achieve uploading the zip file to the container

## CD - Code Deployment
- We are using `Render.com` to do auto-deployment whenever the code is pushed to `main` branch. **_Note:_** _By default, we restricted pushing the changes to `main` directly._ 
- When the PR gets approved and merged the code changes to `main` branch, automatically `render.com` triggers the `Auto-Deploy`.

<img width="1005" alt="image" src="https://github.com/Syntax-Meridian/TesseractCMS/assets/6505932/ab78f35c-90d1-4f7a-8271-9f70d0dbf15f">

<img width="1009" alt="image" src="https://github.com/Syntax-Meridian/TesseractCMS/assets/6505932/2934932c-238e-4cbc-ab5a-c990549a2d30">

&nbsp;&nbsp;&nbsp;
> Note: We are not using `Github workflow jobs` to achieve auto deployment using `Deploy Hook` url.
<img width="1014" alt="image" src="https://github.com/Syntax-Meridian/TesseractCMS/assets/6505932/46ec579d-a6ae-42b4-9462-db6b82e90f8e">
