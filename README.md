# mmoumani-argocd-config

Manifests that Argo CD deploys for part 3 of Inception-of-Things.

Argo CD watches the `app/` folder of this repository and applies it to the `dev` namespace:

- `app/deployment.yaml`: runs `wil42/playground` on port 8888
- `app/service.yaml`: `svc-wil-playground`, port 8080 → 8888

To switch the app version, change the image tag in `app/deployment.yaml` (`v1` ↔ `v2`), then commit and push.
