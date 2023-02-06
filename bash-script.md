### Why we as devops engineers should learn programming language?
we should learn programming language(bash script, python, golang) in order to write automation scripts(trigger pipeline, backup, restore, renew certificate,...), add some features to applications, midleware apps, controller, provider, operator,...

- an accounting application (main app)--> **developers** 
- some policies should execute on production environment (sentinel, opa, tf2, compliance) --> **platform engineering tream**

  - ***Sentinel** is a multi-cloud infrastructure as code (IaC) tool developed by Hashicorp. It helps organizations define and enforce policies for their cloud infrastructure.*
  - ***OPA (Open Policy Agent)**: OPA is an open-source, general-purpose policy engine that can be used to enforce policies across multiple platforms and technologies. It can be used to implement fine-grained access control, data validation, and other policy-related tasks.*
  - ***TF2 (Terraform v2)**: Terraform is an infrastructure as code (IaC) tool that allows you to provision, manage, and version control infrastructure resources. Terraform v2 is the latest version of Terraform, which includes several major improvements and new features compared to the previous version.*
  - ***Compliance**: Compliance refers to the act of adhering to a set of regulations, standards, or policies. In the context of technology, compliance often refers to ensuring that an organization's systems and processes meet legal and regulatory requirements, such as data privacy laws or security standards.*
- add some features on prometheus application (add user/pass on dashboard) --> **Devops team (devops engineer)**
- write a terraform provider and integrate it with our cloud / write a controller in order to send a notification when an application is deployed on our kubernetes cluster --> **Devops Team (devops stack developer/ stack integration developer)**  
- write some midleware application to integrate main app with serverless environment(AWS, GCP,...) / write a midleware in order to connect a serverless DB with our main app --> **Cloud developer** 
---
# Bash scrrip:
- extension is not important in unix, but The ".sh" extension is used to indicate that the file is a shell script and to associate it with the correct interpreter for execution.
- required permissions to execute a script: **r-x**
- How does unix base OS recognize a file is executable:
  - compiled app: with file headers that shows this is a linked binary with a special format.
  - script (interpreter) app: with `#!/path/to/interpreter`

- ex1:
> mkdir bash_dir && cd bash_dir && touch test.sh && chmod +x test.sh
```
#!/bin/bash
echo "hello devops"
```
> mkdir python_dir && cd python_dir && touch test.py && chmod +x test.py
```
#!/usr/bin/python3
print("hello devops")
```