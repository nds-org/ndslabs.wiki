This document describes the process of releasing a new stable image tag/version for V2 Workbench.

## webui + apiserver + specs
1. Roll versions forward, synchronize Swagger specs (copy server -> client + regen)
    * workbench-apiserver-python
        * `openapi/swagger-v1.yml`: Read by /api/v1/version endpoint and github actions
    * workbench-webui
        * `public/swagger.yml`: This should match the version from API server
        * `package.json`: Read by /api/v1/version endpoint and github actions
    * workbench-helm-chart
        * `values.yaml`: NDS Labs API Server + UI Docker image version tags
2. (Optional) create release branch
    * Thorough testing, then more testing until ready to merge
3. Checkout `main`, pull in release branch (or develop), push to `main`
    * `git checkout main && git pull origin release-x.x.x && git push origin main` 
    * Pushes to `main` will trigger new Docker images to be built and pushed automatically
4. Tag `main` with new version number (freshly tested and stable)
    * Add CHANGELOG / patch notes here for each tagged repo that contains changes
5. Wait for newly-tagged resources to automatically finish building and pushing Docker images
    * Run a quick smoke test with newly-tagged resources
    * Fix any last-minute errors directly on main and recreate release
6. Backport any missing changes from main into develop
    * This should include, at the very least, a commit from the release branch that rolls forward to new version numbers
    * `git checkout develop && git pull origin main && git push origin develop` 
    * Aside: Why does this not work with a PR?

## `workbench-helm-chart`
Repeat the same steps 1-6 for `workbench-helm-chart`

1. Roll versions forward
    * workbench-helm-chart
        * `values.yaml`: NDS Labs API Server + UI Docker image version tags






### Legacy (V1) Workbench
* ndslabs v1.x
    * ~~`gui/swagger.yaml`~~: NDS Labs swagger API spec version number
    * ~~`apiserver/cmd/clientVersion.go`~~: NDS Labs CLI version number / build date
    * ~~`gui/package.json`~~: NDS Labs UI  / webserver NPM package version number
    * ~~`gui/ConfigModule.js`~~: NDS Labs UI Angular app build version number
* kubeadm-bootstrap v1.x
    * ~~`install-kubeadm.bash`~~: Kubernetes / Docker version numbers
    * ~~`init-master.bash`~~: Helm version numbers
* kubeadm-terraform v1.x
    * ~~`assets/bootstrap.sh`~~: git release/tag/version number