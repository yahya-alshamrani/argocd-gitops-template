## Bootstraping this repo
1. Install Kustomize-cli be following the steps in Kustomize docs [URL](https://kubectl.docs.kubernetes.io/installation/kustomize/binaries/)

1. Clone this repo locally
    ```bash
    git clone https://github.com/yahya-alshamrani/argocd-gitops-template.git
    ```

1. Navigate to path and run the command below
    ```bash
    cd argocd-gitops-template && kustomize build platform/argocd | k apply -f -
    ```

1. Fork this repo or clone it and pushed to your repo

1. Change <YOUR_REPO_URL> in these twp files to point to repo where you pushed this repo
    ```
    argocd/application-apps.yaml
    argocd/application-platform.yaml
    ```

1. Apply argocd root applications resouces
    ```bash
    kubectl apply -f argocd/
    ```

1. Change <YOUR_REPO_URL> in `platform/argocd-apps/argocd-app.yaml` and `platform/argocd-apps/sealed-secrets-app.yaml` so it will be deployed automatically in your cluster other wise delete the whole content of `platform` dir

## Add application

1. Create a kustomization file structure of the application

    -   for helm chart application you can use the structure in `platform/sealed-secrets`

    -   for kustomization application you can use the structure in `applications/myapp`

1. place the new applicatyion directory under `applications` directory

1. Create Argocd Application and ImageUpdater resources and store them in one file in `applications/argocd-apps`

1. Update `applications/argocd-apps/kustomization.yaml` to include the new yaml from privouse step


## Add platform service

1. Create a kustomization file structure of the application

    -   for helm chart application you can use the structure in `platform/sealed-secrets`

    -   for kustomization application you can use the structure in `applications/myapp`

1. place the new platform service directory under `platform/<cluster-name>/` directory

1. Create Argocd Application resource and store them in one file in `platform/<cluster-name>/argocd-apps`

1. Update `platform/<cluster-name>/argocd-apps/kustomization.yaml` to include the new yaml from privouse step
