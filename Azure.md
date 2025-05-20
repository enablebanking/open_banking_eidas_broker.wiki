### High-level diagram of the setup

![eidas broker setup diagram](https://ucarecdn.com/26ffd2a5-4b76-4213-81e9-612f6347512a/-/preview/661x481/)

## Resources used 
- Container Apps
- Virtual networks

## Creating Virtual Network

Go to Virtual networks > Create

- Resource Group: Use existing or create new one
- Virtual network name: eidas-broker-vnet (for example)
- Region: Choose freely
- Security: Default
- IP addresses: Default

Go to `Review + create` and press `Create`

## Creating Container App

Go to Container Apps > Create > Container App

- Resource Group: Choose the same as Virtual network
- Container app name: eidas-broker (for example)
- Deployment source: Container image
- Container Apps environment: Choose the same region as in virtual network: Create new environment
    - Environment name: eidas-broker-env (for example)
    - Zone redundancy: Choose freely (Disabled might be sufficient enough)
    - Workload profiles: Default
    - Monitoring: Default
    - Networking:
        - Public Network Access: Enable
        - Use your own virtual network: Yes
        - Virtual network: Choose eidas-broker-vnet (created earlier)
        - Subnet: Any, create new one if not created automatically
    - Press `Create`
- Continue to `Container` step
- Container details:
    - Name: eidas-broker (for example)
    - Image source: Docker Hub or other registries
    - Image type: Public
    - Registry login server: ghcr.io
    - Image and tag: enablebanking/eidas_broker:latest
- Container resource allocation:
    - Workload profile: Default
    - CPU and memory: 0.25 CPU cores, 0.5 Gi memory
- Continue to `Ingress` step
    - Ingress: Enabled
    - Ingress traffic: Accepting traffic from anywhere
    - Ingress type: TCP
    - Target port: 443
    - Exposed port: 2443 (443 and 80 are reserved by Azure)
- Continue to `Review + create` step and Press `Create`

## Adding certificates to container app task

**Disclaimer**: You can also use KeyVault to store and mount your certificates and keys. This might be useful for you if you already store your open banking certificates in the service.

Go to Container Apps > eidas-broker (created in former step) > Security > Secrets > Add

- Create the server certificate files (broker_tls directory) per README
- Add the files from broker_tls and open_banking_certs directories as secrets:
    - Key: qwac-crt (for example)
    - Type: Container Apps Secret
    - Value: paste certificate/key value in PEM format
    (repeat for all files)
- Go to Application > Volumes > Add
    - Volume type: Secret
    - Name open-banking-certs
    - Uncheck `Mount all secrets`
    - Add the secrets that should be in the open_banking_certs directory and edit the file path to include correct file file extension (i.e. Secret: qwac-crt, File path: qwac.crt)
    - Press `Add`
    - Press `Save as new revision`
- Go to Application > Volumes > Add
    - Repeat the earlier step for secrets to be mounted in the broker_tls folder
- Go to Application > Containers > Volume mounts > Add
    - Volume name: open-banking-certs (from volumes)
    - Mount path: /app/open_banking_certs
    - Volume name: broker-tls (from volumes)
    - Mount path: /app/broker_tls
    - Press `Save as new revision`

## Restricting access by IP

Go to Container Apps > eidas-broker (created in earlier step) > Networking > Ingress > IP Restrictions

- IP Security Restrictions Mode: Allow traffic from IPs configured below, deny all other traffic
- Add
    - IPv4 address range: The IP you receive from Enable Banking that they use to access the service
    - Name: Choose freely
    - Description: Choose freely
    - Press `Create`
- Press `Save`

## Sharing access with Enable Banking API
Go to Container Apps > eidas-broker (created in earlier step) > Overview

- Copy the Application Url and share it with Enable Banking
- Share the names of the files inside the /app/open_banking_certs directory

## Updating open banking certificates
When your open banking certificates expire, you will need to make sure new ones are available in the eIDAS broker alongside the old ones.

Go to Container Apps > eidas-broker (created in former step) > Security > Secrets > Add
- Add the new certificates/keys in PEM format
- Go to Container Apps > eidas-broker (created in former step) > Application > Volumes
    - Edit the open-banking-certs volume
    - Add the new certificate/key secrets in a similiar way the existing ones are defined
    - Press `Save`
- Press `Save as new revision`

## Updating server certificates

Go to Container Apps > eidas-broker (created in former step) > Security > Secrets > Add
- Add the new certificates/keys in PEM format
- Go to Container Apps > eidas-broker (created in former step) > Application > Volumes
    - Edit the broker-tls volume
    - Add the new certificate/key secrets in a similiar way the existing ones are defined
    - Press `Save`
- Press `Save as new revision`

## Updating broker version
Go to Container Apps > eidas-broker (created in earlier step) > Application > Revision and replicas
- Go to the active revision of eidas-broker
- Press `Restart revision`