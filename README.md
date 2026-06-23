# Ultimately Managing Tenant Configuration with GitOps using Flux

![FluxCD](https://img.shields.io/badge/FluxCD-3E67B1?style=flat-square&logo=flux&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![License](https://img.shields.io/badge/License-MIT--0-green?style=flat-square)

This is a tenant GitOps configuration sample repository for Flux, related to the project [ultimate-eks-gitops-infra](https://github.com/SviatoslavShafulin/ultimate-eks-gitops-infra).

Tenants are on-boarded on Kubernetes clusters by platform administrators, who are in charge of creating a *Namespace* for the tenant, setting appropriate quotas, creating a *ServiceAccount* and RBAC with permissions restricted to the Namespace and a [GitRepository](https://fluxcd.io/docs/components/source/gitrepositories/) *Custom Resource* pointing to the tenant repository (this one). Flux impersonates the aforementioned *ServiceAccount* to reconcile resources from the tenant repository, so the platform administrator can limit permissions of the tenant to create resources in the cluster. See the [tenant folder](https://github.com/SviatoslavShafulin/ultimate-eks-gitops-infra/tree/main/tenants/base/podinfo-team) on the ultimate-eks-gitops-infra repository for more details.

This repository is owned by a development team and stores the Kubernetes manifests, [Kustomizations](https://fluxcd.io/docs/components/kustomize/api/) and [HelmReleases](https://fluxcd.io/docs/components/helm/helmreleases/) *Custom Resources* to deploy the application(s) on the Kubernetes clusters. For each tenant, there's a Kustomization on the platform team repository pointing to a tenant repository, branch and path. 

For more information, check the [ultimate-eks-gitops-infra documentation](https://github.com/SviatoslavShafulin/ultimate-eks-gitops-infra).