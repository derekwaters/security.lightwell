security.lightwell.nexus_config_lightwell
=========

An Ansible role for creating and updating repositories in Sonatype Nexus.

Role Variables
--------------

The following environment variables are required for this role if you are configuring any of the production Lightwell repositories.

| Environment Variable Name                                | Required | Default Value | Description                                                                                  |
|----------------------------------------------|:--------:|---------------|----------------------------------------------------------------------------------------------|
| LIGHTWELL_USER                    | Yes      | None          | The Lightwell service username (org-id|account)
| LIGHTWELL_TOKEN                   | Yes      | None          | The Lightwell service token

The following variables are required for this role.

| Variable Name                                | Required | Default Value | Description                                                                                  |
|----------------------------------------------|:--------:|---------------|----------------------------------------------------------------------------------------------|
| nexus_config_lightwell_include_demo_maven                    | No      | False          | Indicates whether to create the demo maven (Java) repositories in Nexus.
| nexus_config_lightwell_include_prod_maven                    | No      | False          | Indicates whether to create the live maven (Java) repositories in Nexus.
| nexus_config_lightwell_include_prod_pypi                    | No      | False          | Indicates whether to create the live pypi (Python) repositories in Nexus.
| nexus_config_lightwell_include_prod_npm                    | No      | False          | Indicates whether to create the live npm (Javascript) repositories in Nexus.

The following variables are used to configure the connection to the Sonatype Nexus API.

| Variable Name                                | Required | Default Value | Description                                                                                  |
|----------------------------------------------|:--------:|---------------|----------------------------------------------------------------------------------------------|
| nexus_api_scheme                    | No      | `https`          | The HTTP scheme used to connect to the Nexus API. Valid values are `http` and `https`.
| nexus_api_hostname             | Yes       | None          | The hostname of the Nexus API server.
| nexus_api_port | No       | 8082          | The port number used to connect to the Nexus API.
| nexus_api_admin_username | No       | admin          | The username of a user with admin rights against the Nexus API.
| nexus_api_admin_password | Yes       | None          | The password of a user with admin rights against the Nexus API.


Example Playbook
----------------

The following playbook shows how to create a Nexus repository.

```yaml
---
- name: Apply Nexus Configuration
  hosts: localhost
  connection: local

  tasks:
    - name: Configure Lightwell in Sonatype Nexus
      ansible.builtin.include_role:
        name: security.lightwell.nexus_config_lightwell
```

License
-------

GPL-2.0-or-later

Author Information
------------------

Derek Waters (dwaters@redhat.com)
