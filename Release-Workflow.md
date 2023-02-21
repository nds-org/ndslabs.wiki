# Release Workflow
This document describes the process of releasing a new stable image tag/version for Workbench.

## Repositories
Depending on the type of release, we would select from one of the following set of repos:
* For Workbench release: ~~`ndslabs` and `workbench-helm-chart`~~ for all subrepos of `ndslabs`
* For deploy process release: `kubeadm-bootstrap` and `kubeadm-terraform`

## Steps
1. For each repo: branch off of `develop` to create a release branch
2. Roll versions forward
    * ndslabs
        * gui/swagger.yaml: NDS Labs swagger API spec version number
        * apiserver/cmd/clientVersion.go: NDS Labs CLI version number / build date
        * gui/package.json: NDS Labs UI  / webserver NPM package version number
        * gui/ConfigModule.js: NDS Labs UI Angular app build version number
    * workbench-helm-chart
        * values.yaml: NDS Labs API Server + UI Docker image version tags
    * kubeadm-bootstrap
        * install-kubeadm.bash: Kubernetes / Docker version numbers
        * init-master.bash: Helm version numbers
    * kubeadm-terraform
        * kubeadm-bootstrap git release/tag: assets/bootstrap.sh
3. PR from release branch to master
    * Thorough testing, then more testing, then merge to master
4. Tag main with new version number (freshly tested and stable)
    * Any new merges and tags will trigger new Docker images to be built
5. Wait for newly-tagged resources to automatically finish building and pushing Docker images
    * Run a quick smoke test with newly-tagged resources
    * Fix any last-minute errors directly on master and recreate release
6. Backport any missing changes from release-x.x.x into develop
    * This should include, at the very least, a commit from the release branch that rolls forward to new version numbers
    * git checkout develop && git pull origin master && git push origin develop? Why does this not work with a PR...