wildfly validation role
=======================

Role to validate that the app server installed was successful
and the associated systemd service is currently running.

<!--start argument_specs-->
Role Defaults
-------------

| Variable | Description | Default |
|:---------|:------------|:--------|
|`wildfly_validation_user`| POSIX user account for WildFly | `wildfly` |
|`wildfly_validation_group`| POSIX group for WildFly | `{{ wildfly_validation_user }}` |
|`wildfly_validation_service_name`| Systemd service name for WildFly | `wildfly` |
|`wildfly_validation_install_workdir`| WildFly installation directory (where the server files are unzipped) | `/opt/wildfly/` |
|`wildfly_validation_home`| WildFly installation directory (WILDFLY_HOME) | `{{ wildfly_validation_install_workdir }}wildfly-{{ wildfly_validation_version }}/` |
|`wildfly_validation_http_port`| Port to verify the WildFly server is listening to requests | 8080 |
|`wildfly_validation_controller_port`| Port to use to verify CLI connection to the WildFly server | 9990 |
|`wildfly_validation_validate_certs`| Validate the TLS certificate when checking the HTTPS web connector | `false` |


Role Variables
--------------

* No required variables
<!--end argument_specs-->

## Example playbook

### WildFly service using an offset port

Validate a WildFly service that was created using port offset of 100.

```yaml
- name: Verify
  hosts: all
  gather_facts: false
  collections:
    - middleware_automation.wildfly
  roles:
    - wildfly_validation
  vars:
    wildfly_http_port: 8180
    wildfly_controller_port: 10090
```

## Author Information

* [Ranabir Chakraborty](https://github.com/RanabirChakraborty)
