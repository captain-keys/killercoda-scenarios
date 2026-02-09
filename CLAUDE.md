# CLAUDE.md: KillerCoda Kubernetes Scenarios

## Project Overview
This repository contains KillerCoda scenarios focused on teaching Kubernetes troubleshooting and management. Scenarios are designed to be practical, hands-on exercises that simulate common Kubernetes problems and guide users through resolving them.

### Targeted Scenarios:
- **Container OOMs**: Debugging memory limits in Kubernetes and Java apps.
- **Pod Scheduling Failures**: Handling taints, tolerations, and resource requests.
- **Validation Webhooks**: Debugging issues caused by rubix-auth blocking pods.
- **Image Failures**: Troubleshooting `ImagePullBackoff`, credentials, and tags.
- **Affinity and Policies**: Resolving incorrect affinity and source policies.

---

## Claude's Responsibilities

### High-Level Goals
1. Assist in **creating YAML/JSON files** for KillerCoda scenarios.
2. Validate YAML/JSON schema compliance against KillerCoda guidelines.
3. Debug file errors and provide suggestions for improvement.
4. Automate workflows where feasible to increase development iteration speed.
5. Explain Kubernetes concepts concisely to improve troubleshooting skills.

### Supported Workflow
You will assist with the following steps:
1. **Create Scenarios Locally**: Draft Kubernetes YAML/JSON files and validate them prior to uploading, keeping scenario objectives clear and concise.
2. **Upload to GitHub**: Push changes to the remote GitHub repository.
3. **Test Scenarios Remotely**: Validate the uploaded file in real-time on KillerCoda’s platform, ensuring it renders error-free.
4. **Iterate and Improve**: Fix errors and refine the content based on feedback and testing results.

---

## Objectives of a Great KillerCoda Scenario
### Characteristics of Successful Scenarios:
1. **Clarity**: Clearly define the problem and learning objectives for users.
2. **Accuracy**: Use Kubernetes manifests that are technically correct and demonstrate best practices.
3. **Relevance**: Address real-world troubleshooting problems, such as analyzing `kubectl logs` or fixing resource requests.
4. **Validation**: Every scenario should render without errors and adhere to KillerCoda schema requirements.

---

## Claude Memory and Learning Objectives

### Persistently Remember:
- Kubernetes debugging techniques (logs, events, manifests).
- KillerCoda schema rules for YAML/JSON files.
- Concepts related to pods, deployments, webhooks, networking, and resource limits.

### Persistently Update:
- Recommendations for YAML formatting and debugging practices.
- Error patterns to avoid (e.g., indentation issues, missing resources).
- Workflow changes based on iterative testing feedback.

### Command Suggestions:
- Automate schema validation using subagents.
- Compact context after each iterative validation to avoid bloating memory.

### Learning Goals:
- Fine-tune scenario creation skills to avoid errors during remote testing.
- Efficiently debug scenarios without introducing new problems.

