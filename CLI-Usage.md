# CLI Usage

This document provides an overview of how to use the Synapse Command Line Interface (CLI) to interact with various resources such as workflows, correlators, and namespaces.

## Table of Contents

- [Getting Started](#getting-started)
- [CLI Commands](#cli-commands)
  - [Configuration Commands](#configuration-commands)
  - [Workflow Commands](#workflow-commands)
  - [Workflow Instance Commands](#workflow-instance-commands)
  - [Operator Commands](#operator-commands)
  - [Correlator Commands](#correlator-commands)
  - [Namespace Commands](#namespace-commands)
  - [Document Commands](#document-commands)
  - [Service Account Commands](#service-account-commands)
- [Help and Documentation](#help-and-documentation)

## Getting Started

Before using the CLI, ensure you have it installed and configured. You can download the CLI from the Synapse repository or the official website. To configure the CLI, use the `synapse config` command to set up your environment and authentication details.

```
synapse config --help
```

## CLI Commands

### Configuration Commands

- **Delete API Configuration**

  `synapse config delete-api <name>`

  Deletes the API configuration with the specified name.

- **Get All API Configurations**

  `synapse config get-apis`

  Retrieves all configured APIs.

- **Set API Configuration**

  `synapse config set-api <name> [options]`

  Configures the API used by the Synapse CLI. This command requires the name of the configuration to be set. Additional options are available for specifying the server and token.

  **Options:**

  - `-s, --server <server>`  
    The address of the API server to use.

  - `-t, --token <token>`  
    The token used to authenticate on the API server.

  - `-?, -h, --help`  
    Show help and usage information.

  **Example:**

  ```sh
  synapse config set-api my-api --server https://api.example.com --token my-secret-token

---

### Workflow Commands

- **Create a Workflow**

  ```bash
  synapse workflow create --name <workflow-name> --namespace <namespace> --definition <definition-file>
  ```

  Creates a new workflow with the specified name, namespace, and definition file.

- **List Workflows**

  ```bash
  synapse workflow list --namespace <namespace>
  ```

  Lists all workflows within a given namespace.

- **Get Workflow**

  ```bash
  synapse workflow get --name <workflow-name> --namespace <namespace>
  ```

  Retrieves details of a specific workflow.

- **Update Workflow**

  ```bash
  synapse workflow update --name <workflow-name> --namespace <namespace> --definition <definition-file>
  ```

  Updates the definition of an existing workflow.

- **Delete Workflow**

  ```bash
  synapse workflow delete --name <workflow-name> --namespace <namespace>
  ```

  Deletes a specific workflow.

---

### Workflow Instance Commands

- **Get Workflow Instance**

  ```bash
  synapse workflow-instances get --name <name> --namespace <namespace>
  ```

  Retrieves details of the specified workflow instance.

- **Get Workflow Instance Output**

  ```bash
  synapse workflow-instances get-output --name <name> --namespace <namespace>
  ```

  Retrieves the output of the specified workflow instance.

- **List Workflow Instances**

  ```bash
  synapse workflow-instances list --namespace <namespace>
  ```

  Lists all workflow instances within a given namespace.

- **Delete Workflow Instance**

  ```bash
  synapse workflow-instance delete --name <workflow-instance-name> --namespace <namespace>
  ```

  Deletes the specified workflow instance.

---

### Operator Commands

- **Create a Operator**

  ```bash
  synapse operator create --name <operator-name> --namespace <namespace> --definition <definition-file>
  ```

  Creates a new operator with the specified name, namespace, and definition file.

- **List Operators**

  ```bash
  synapse operator list --namespace <namespace>
  ```

  Lists all operators within a given namespace.

- **Get Operator**

  ```bash
  synapse operator get --name <operator-name> --namespace <namespace>
  ```

  Retrieves details of a specific operator.

- **Update Operator**

  ```bash
  synapse operator update --name <operator-name> --namespace <namespace> --definition <definition-file>
  ```

  Updates the definition of an existing operator.

- **Delete Operator**

  ```bash
  synapse operator delete --name <operator-name> --namespace <namespace>
  ```

  Deletes a specific operator.

---

### Correlator Commands

- **Create a Correlator**

  ```bash
  synapse correlator create --name <correlator-name> --namespace <namespace> --definition <definition-file>
  ```

  Creates a new correlator with the specified name, namespace, and definition file.

- **List Correlators**

  ```bash
  synapse correlator list --namespace <namespace>
  ```

  Lists all correlators within a given namespace.

- **Get Correlator**

  ```bash
  synapse correlator get --name <correlator-name> --namespace <namespace>
  ```

  Retrieves details of a specific correlator.

- **Update Correlator**

  ```bash
  synapse correlator update --name <correlator-name> --namespace <namespace> --definition <definition-file>
  ```

  Updates the definition of an existing correlator.

- **Delete Correlator**

  ```bash
  synapse correlator delete --name <correlator-name> --namespace <namespace>
  ```

  Deletes a specific correlator.

---

### Namespace Commands

- **Create a Namespace**

  ```bash
  synapse namespace create --name <namespace-name> --description <description>
  ```

  Creates a new namespace with the specified name and description.

- **List Namespaces**

  ```bash
  synapse namespace list
  ```

  Lists all namespaces.

- **Get Namespace**

  ```bash
  synapse namespace get --name <namespace-name>
  ```

  Retrieves details of a specific namespace.

- **Update Namespace**

  ```bash
  synapse namespace update --name <namespace-name> --description <description>
  ```

  Updates the description of an existing namespace.

- **Delete Namespace**

  ```bash
  synapse namespace delete --name <namespace-name>
  ```

  Deletes a specific namespace.

---

### Document Commands

- **Create Document**

  ```bash
  synapse document create --name <document-name> --namespace <namespace> --file <document-file>
  ```

  Creates a new document within the specified namespace.

- **List Documents**

  ```bash
  synapse document list --namespace <namespace>
  ```

  Lists all documents within a given namespace.

- **Get Document**

  ```bash
  synapse document get --name <document-name> --namespace <namespace>
  ```

  Retrieves details of a specific document.

- **Update Document**

  ```bash
  synapse document update --name <document-name> --namespace <namespace> --file <document-file>
  ```

  Updates the contents of an existing document.

- **Delete Document**

  ```bash
  synapse document delete --name <document-name> --namespace <namespace>
  ```

  Deletes a specific document.

---

### Service Account Commands

- **Create Service Account**

  ```bash
  synapse service-account create --name <account-name> --namespace <namespace> --credentials <credentials-file>
  ```

  Creates a new service account with the specified name and credentials.

- **List Service Accounts**

  ```bash
  synapse service-account list --namespace <namespace>
  ```

  Lists all service accounts within a given namespace.

- **Get Service Account**

  ```bash
  synapse service-account get --name <account-name> --namespace <namespace>
  ```

  Retrieves details of a specific service account.

- **Update Service Account**

  ```bash
  synapse service-account update --name <account-name> --namespace <namespace> --credentials <credentials-file>
  ```

  Updates the credentials of an existing service account.

- **Delete Service Account**

  ```bash
  synapse service-account delete --name <account-name> --namespace <namespace>
  ```

  Deletes a specific service account.

## Help and Documentation

For more detailed information on any command, use the `--help` flag:

```bash
synapse <command> --help
```
