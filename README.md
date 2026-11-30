# Argo CD: Your first editable website

This is a tiny GitOps project. The website is a normal `index.html` file.
You can change its text, background color, font, or layout, then push to Git.
Argo CD will notice the change and update the website in Kubernetes.

## Project files

```text
argocd-simple-website/
├── README.md
├── argocd/
│   └── application.yaml
└── kubernetes/
    ├── index.html          # Edit this file to change the website
    ├── kustomization.yaml  # Packages index.html into a ConfigMap
    ├── deployment.yaml
    └── service.yaml
```

## 1. Put the project in GitHub

Create a **public** empty GitHub repository, then run these commands from this folder:

```bash
git init
git add .
git commit -m "Add simple editable website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/argocd-simple-website.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

## 2. Install Argo CD

You need a working Kubernetes cluster and `kubectl` connected to it.

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w
```

Wait for the pods to become ready, then press `Ctrl+C`.

## 3. Open the Argo CD dashboard

In a separate terminal:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open https://localhost:8080.

Get the initial admin password in another terminal:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

Log in with username `admin` and the password printed above.

## 4. Connect Argo CD to your GitHub repository

Edit `argocd/application.yaml` and replace `YOUR_USERNAME` in `repoURL` with your GitHub username.

Commit and push the change:

```bash
git add argocd/application.yaml
git commit -m "Configure my Git repository"
git push
```

Create the Argo CD Application:

```bash
kubectl apply -f argocd/application.yaml
```

Argo CD will deploy the website into the `website-demo` namespace.

Check the resources:

```bash
kubectl get applications -n argocd
kubectl get all -n website-demo
```

## 5. View your website

```bash
kubectl port-forward -n website-demo svc/simple-website 8081:80
```

Open http://localhost:8081. Keep the port-forward command running while viewing the site.

## 6. Make your first change

Open `kubernetes/index.html` in any text editor. Try changing:

- The heading text inside `<h1>...</h1>`
- The paragraph text inside `<p>...</p>`
- The background color in `background: #eef2ff;`
- The heading color in `color: #243b53;`

For example, change the background to `#fff0f0` or the heading to `Hello, GitOps!`.

Save, commit, and push:

```bash
git add kubernetes/index.html
git commit -m "Update website text and colors"
git push
```

Because automated sync is enabled, Argo CD will detect the Git change and update the Kubernetes ConfigMap. The Deployment uses a ConfigMap volume with automatic refresh; allow a short time for the mounted file to update, then refresh the browser.

If it does not update after a couple of minutes, check the Argo CD Application status and refresh the browser.

## 7. Useful commands

```bash
kubectl get applications -n argocd
kubectl get pods -n website-demo
kubectl describe application simple-website -n argocd
```

## 8. Clean up

```bash
kubectl delete -f argocd/application.yaml
kubectl delete namespace argocd
kubectl delete namespace website-demo
```

## The important idea

You only need to edit `kubernetes/index.html` for website changes. `kustomization.yaml` turns that file into a Kubernetes ConfigMap, and Argo CD deploys the result from Git.
