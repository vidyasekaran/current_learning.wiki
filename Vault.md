### Excerpts from HashiCorp Certified: Vault Associate

git for the course: https://github.com/vidyasekaran/hashicorp-certified-vault-associate

https://www.vaultproject.io/

https://www.vaultproject.io/docs/what-is-vault
Vault is a tool for securely accessing secrets. A secret is anything that you want to tightly control access to, such as API keys, passwords, or certificates. Vault provides a unified interface to any secret, while providing tight access control and recording a detailed audit log.

A modern system requires access to a multitude of secrets: database credentials, API keys for external services, credentials for service-oriented architecture communication, etc. Understanding who is accessing what secrets is already very difficult and platform-specific. Adding on key rolling, secure storage, and detailed audit logs is almost impossible without a custom solution. This is where Vault steps in.

### Use Cases

»General Secret Storage - 
»Employee Credential Storage
»API Key Generation for Scripts
»Data Encryption


### Installation
https://www.vaultproject.io/downloads

Added in path and VAULT_ADDR - http://127.0.0.1:8200

### Accessing Vault in Server Mode

> vault server -dev  provides token : 

You may need to set the following environment variable:

PowerShell:
    $env:VAULT_ADDR="http://127.0.0.1:8200"
cmd.exe:
    set VAULT_ADDR=http://127.0.0.1:8200

The unseal key and root token are displayed below in case you want to
seal/unseal the Vault or re-authenticate.

Unseal Key: PfHGND8Mm+zB+Jj2WXaYQRZRyLfqJdzB/KDYJQJaa3k=
Root Token: s.ZrwfWVvvtSFykqU4BGhppTJr


### Running Vault in Command line mode

Type in command line : 

Set this  in properties : VAULT_ADDR  - http://127.0.0.1:8200

> vault status  (we are able to access vault in windows)


### Overview of Secrets Engine - we learnt key/value secrets engine

Huge list of Secretes engine are availble - example : 

https://www.vaultproject.io/docs/secrets

### Overview of Dynamic Secrets

On demand secretes are generated - many vault engines

Vault needs to be integrated with Database or cloud then we can generate and send developers the credentials.

FOR AWS - access key and secret keys are required so we need to integrate vault with aws.