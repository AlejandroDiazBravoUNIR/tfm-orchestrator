# tfm-orchestrator

Punto único de entrada desde Port. Recibe `action_type`, `json_data` y `port_context` (JSON con el contexto del workflow y el identificador de ejecución del nodo), y enruta la petición al repositorio especializado.

| `action_type` | Repositorio destino | Workflow |
|---|---|---|
| `account` | `tfm-account-provisioning` | `provision-environment.yml` |
| `cicd` | `tfm-cicd-resources` | `create-cicd-resources.yml` |
| `infra` | `tfm-infra-deployment` | `deploy-app-infra.yml` |
| `app` | `tfm-app-deployment` | `deploy-application.yml` |
