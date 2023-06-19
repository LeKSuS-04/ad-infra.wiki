### Tasks, resources and dependency graph

The main idea behind the script is breaking the deployment process into multiple easy-to-understand tasks, which depend on each other. This results in [direct acyclic graph](https://en.wikipedia.org/wiki/Directed_acyclic_graph) of tasks and dependencies between them. For example, here is a possible task graph with tasks, which deploys all hosts and ensures that they are up.

```mermaid
graph LR;
    get_ssh_key-->save_terraform_config
    load_config-->save_terraform_config
    save_terraform_config-->deploy_infrastructure
    deploy_infrastructure-->vulnbox_configs
    load_config-->vulnbox_configs
    load_config-->prepare_ansible_inventory
    get_ssh_key-->prepare_ansible_inventory
    deploy_infrastructure-->prepare_ansible_inventory
    vulnbox_configs-->prepare_ansible_inventory
    prepare_ansible_inventory-->ping_hosts
```

Tasks themselves are characterized by only two variables: their dependencies and their dependents. Result of each task is called a `resource` and is stored either in the memory as a variable, or just set to True if it's some fact (for example, `all_hosts_are_up` might be a "fact" resource).

This structure not only provides easy way of breaking down complex process into simple tasks, but also allows executing of multiple tasks at the same time, which increases the speed of deployment. This sounds cool on paper, but in reality isn't much of a gain, since all the long tasks are "blocking" in a sense that they must be executed in order for all the following tasks to run.

This leaves us with an intelligent system, that can automatically construct graph of dependencies for each task, ensure that this graph doesn't contain any cycles and execute obtained sequence of tasks in the correct order.

### Idempotency
It is highly encouraged to make tasks [idempotent](https://en.wikipedia.org/wiki/Idempotence). In other words, the result must be the same, no matter how many times the task is executed. Sometimes tasks are idempotent by themselves (for example, loading config is deterministic and loading the same config will always result in the same value in memory). Other task require a bit of thinking (for example, `get_ssh_key` only generates key if it doesn't find already existing one where it is expected to be located).

Tools, which are used by the script (`terraform` and `ansible`) also encourage use of idempotency. Terraform saves it's state between runs and doesn't re-do anything, that have already been done. With Ansible, it is also considered a good practice to write it's playbooks to be idempotent.
