# Azure Web Hosting Platform

Terraform project for setting up web hosting infrastructure on Microsoft Azure. It provisions a Linux App Service, a private MySQL database, virtual network, and Azure Files storage.

## What it includes

- Linux App Service configured for PHP 8.3
- Private MySQL Flexible Server
- Virtual network and subnets
- Azure Files storage for uploads
- GitHub Actions workflows for Terraform plan, apply, and destroy

## Architecture

```mermaid
flowchart LR
    Actions[GitHub Actions] -->|OIDC| Azure[Azure subscription]
    Actions -->|Terraform state| State[(Azure Storage)]

    subgraph Azure
        App[Linux App Service<br/>PHP 8.3]
        Database[(Private MySQL Flexible Server)]
        Files[(Azure Files share)]

        subgraph Network[Virtual network]
            AppSubnet[App Service subnet]
            DbSubnet[Database subnet]
        end

        App -->|VNet integration| AppSubnet
        Database -->|Private access| DbSubnet
        App -->|Private database connection| Database
        App -->|Mounted at /mounts/uploads| Files
    end
```

## Project structure

```text
Infrastructure/          Main Terraform configuration and modules
  modules/
    database/
    hosting/
    networking/
    storage/
bootstrap/                Terraform state storage and GitHub identity setup
.github/workflows/        GitHub Actions workflows
```

## Requirements

- An Azure subscription
- Terraform 1.16 or compatible
- GitHub Actions enabled for your repository

## Getting started

1. Use the Terraform configuration in `bootstrap/` to create the state storage and GitHub Actions identity.
2. Add the required Azure, Terraform backend, and application settings as repository Actions variables.
3. Run **Terraform Plan** from the Actions tab, or push to `main` to create a plan.
4. Review the plan, then manually run **Terraform Apply** to create the infrastructure.

The **Terraform Destroy** workflow removes the infrastructure. Run it only when you intend to delete those resources.

## Validate locally

From the repository root:

```bash
terraform -chdir=Infrastructure fmt -check -recursive
terraform -chdir=Infrastructure init -backend=false
terraform -chdir=Infrastructure validate
```

## Contributing

Contributions are welcome. Open an issue to discuss a change, then submit a pull request with a clear description. Run the validation commands above before submitting.

Ideas for future improvements include adding monitoring, automating Terraform checks on pull requests, and making infrastructure settings configurable.

## License

Licensed under the [Apache License 2.0](LICENSE).
