wildfly_crypto_assessment
=========================

Read-only cryptographic inventory and post-quantum (PQC) readiness assessment of a WildFly or JBoss EAP instance. It produces a JSON inventory, a Markdown readiness report and a CycloneDX 1.6 CBOM.

The role records the current security posture and whether post-quantum algorithms can be enabled. It does **not** change anything on the target host: every task reports `ok` and the role also runs under `--check`.

It collects:

* **TLS endpoints:** Undertow HTTPS listeners and the HTTPS management interface. For each one it records the Elytron `server-ssl-context` (protocols, `cipher-suite-filter`, `cipher-suite-names`) or the legacy security realm, plus a live `openssl s_client` handshake showing the negotiated protocol, cipher, key exchange group and server key size. A second handshake offers only the hybrid group `X25519MLKEM768`, to check whether the server can negotiate ML-KEM.
* **Management interfaces:** whether HTTP management and CLI traffic is protected by TLS.
* **Key stores and certificates:** type, clear-text passwords, auto-generated self-signed certificates, and each entry's key algorithm, key size or curve, signature algorithm and expiry. Certificates are read through the management model (`read-alias`), so key store passwords are never needed.
* **JDK:** version, vendor, `java.security`, whether the RHEL system crypto policy is honoured, security providers, enabled TLS protocols and cipher suites, `jdk.tls.disabledAlgorithms`, `jdk.tls.namedGroups`, and whether the JDK provides **ML-KEM, ML-DSA and SLH-DSA** at the JCA level. This is detected from the provider services, not guessed from the version: Red Hat OpenJDK 17 and 21 builds include ML-KEM and ML-DSA backports.
* **Host:** RHEL crypto policy, FIPS mode, OpenSSL version.
* **Service-to-service traffic paths:** datasources and XA datasources, mod_cluster proxies, JGroups stacks (`SYM_ENCRYPT`/`ASYM_ENCRYPT`), ActiveMQ connectors and acceptors, OIDC providers, remoting outbound connections, and outbound socket bindings.

It then produces findings classified with the same taxonomy as `pqc.ansible`:

| Field | Values |
|:------|:-------|
| `quantum_status` | `classical`, `hybrid`, `pqc_only`, `n/a` |
| `status` | `hardenable` (fixable today with configuration), `blocked_upstream` (needs PQC support in the JDK, WildFly/EAP or the CA), `manual` (review needed) |
| `severity` | `high`, `medium`, `low`, `info` |

Each finding references the relevant standards: NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA), NSA CNSA 2.0 and NIST SP 800-52r2.

| ID | Finding |
|:---|:--------|
| WFCA-TLS-001 | Classical key exchange on a TLS endpoint (harvest-now-decrypt-later exposure) |
| WFCA-TLS-002 | TLS 1.3 not enabled or not negotiated (hybrid key exchange needs TLS 1.3; Elytron keeps TLS 1.3 off until `cipher-suite-names` is set) |
| WFCA-TLS-003 | Negotiated cipher is not AES-256 (CNSA 2.0) |
| WFCA-TLS-004 | TLS 1.2 still accepted |
| WFCA-TLS-005 | TLS handshake probe failed |
| WFCA-MGMT-001 | Management interface without TLS |
| WFCA-KS-001..005 | JKS key store, clear-text key store password, auto-generated self-signed certificate, legacy security realm, truncated key store inventory |
| WFCA-CERT-001..006 | Classical certificate, key below RSA-3072 / P-384, expiring certificate, classical certificate valid past the CNSA 2.0 deadline, self-signed server certificate, classical trust anchors |
| WFCA-JDK-001..002 | JDK without ML-KEM/ML-DSA, effective JDK security settings unavailable |
| WFCA-PLAT-001..002 | LEGACY crypto policy, FIPS mode disabled |
| WFCA-PATH-001..003 | Unencrypted, classically encrypted or undetermined service-to-service connection |
| WFCA-SRV-001 | Server not reachable; runtime configuration not assessed |


Requirements
------------

* WildFly 26+ or JBoss EAP 7.4 / 8.x in standalone mode, running, with the management interface reachable from the host (local `jboss-cli.sh` authentication is used, so no management user is required).
* When the server is not running, only the JDK and host checks run, and the report is marked `not_assessed`.
* `openssl` on the target host for handshake probes. OpenSSL 3.5+ (RHEL 9.6+/10) is needed for the hybrid ML-KEM probe. Without it the probes are skipped; the role never installs packages.
* Any JDK supported by the collection (8, 11, 17, 21, Temurin or newer). On JDK 8, where `-XshowSettings:security` is unavailable, values are read from `java.security`.

Note: the first TLS handshake against a key manager configured with `generate-self-signed-certificate-host` (the upstream default) makes WildFly create its demo certificate. This is server behaviour, not a change made by the role.


Outputs
-------

* Fact `wildfly_crypto_assessment_report`, holding the full inventory, findings and summary (`summary.quantum_readiness` is `pqc_ready`, `quantum_vulnerable` or `not_assessed`).
* On the controller, in `wildfly_crypto_assessment_report_dir`:
  * `<inventory_hostname>-<instance>-crypto-assessment.json`: machine-readable inventory (`schema_version` 1.0)
  * `<inventory_hostname>-<instance>-crypto-assessment.md`: human-readable readiness report
  * `<inventory_hostname>-<instance>-crypto-assessment.cdx.json`: [CycloneDX 1.6](https://cyclonedx.org/capabilities/cbom/) Cryptography Bill of Materials (CBOM)
* Fact `wildfly_crypto_assessment_cbom`, holding the same CBOM.

The CBOM describes the server (`metadata.component`) and the JDK (`platform` component, with its post-quantum JCA services as properties). Each of the following is a `cryptographic-asset` component:

| assetType | Content |
|:----------|:--------|
| `protocol` | One per TLS endpoint: negotiated TLS version and cipher suite, linked to its algorithms and certificates |
| `algorithm` | Key exchange groups, ciphers, hashes, signature and public key algorithms, with `primitive`, `classicalSecurityLevel` and `nistQuantumSecurityLevel` (0 = vulnerable to a quantum computer) |
| `certificate` | Subject, issuer, validity, signature algorithm and public key references |
| `related-crypto-material` | Certificate public keys (algorithm and size) |

Properties prefixed `wildfly_crypto_assessment:` carry the `quantum_status` classification, key store details and probe results. The `dependencies` section links server, then protocol, then algorithms and certificates, then keys.


<!--start argument_specs-->
Role Defaults
-------------

| Variable | Description | Default |
|:---------|:------------|:--------|
|`wildfly_crypto_assessment_version`| WildFly version, used to compute the default installation directory | `42.0.0.Final` |
|`wildfly_crypto_assessment_install_workdir`| Root directory of the installation | `/opt/wildfly/` |
|`wildfly_crypto_assessment_home`| WildFly installation directory (contains bin/jboss-cli.sh) | `{{ wildfly_crypto_assessment_install_workdir }}wildfly-{{ wildfly_crypto_assessment_version }}/` |
|`wildfly_crypto_assessment_instance_name`| Instance name, used for the systemd environment file and report file names | `wildfly` |
|`wildfly_crypto_assessment_requires_become`| Whether reading the management model and key material requires privilege escalation | `True` |
|`wildfly_crypto_assessment_jboss_cli_controller_host`| Management interface host | `localhost` |
|`wildfly_crypto_assessment_jboss_cli_controller_port`| Management interface port (before port offset) | `9990` |
|`wildfly_crypto_assessment_port_range_offset`| Value of jboss.socket.binding.port-offset for the instance | `0` |
|`wildfly_crypto_assessment_jboss_cli_timeout`| Seconds jboss-cli waits for each management operation | `30` |
|`wildfly_crypto_assessment_no_log`| Hide raw management model output, which contains clear-text credential references | `True` |
|`wildfly_crypto_assessment_max_aliases`| Maximum number of entries inventoried per key store | `500` |
|`wildfly_crypto_assessment_java_home`| JDK to assess; when empty it is read from the running server, the systemd environment file or the PATH | `''` |
|`wildfly_crypto_assessment_sysconfig_file`| Environment file written by wildfly_systemd (JAVA_HOME, JAVA_OPTS) | `/etc/sysconfig/{{ wildfly_crypto_assessment_instance_name }}.conf` |
|`wildfly_crypto_assessment_probe_enabled`| Run openssl s_client handshakes from the target host against each TLS endpoint | `True` |
|`wildfly_crypto_assessment_probe_timeout`| Seconds before a TLS probe is abandoned | `10` |
|`wildfly_crypto_assessment_probe_hybrid_group`| Hybrid post-quantum group offered by the second probe | `X25519MLKEM768` |
|`wildfly_crypto_assessment_extra_endpoints`| Additional TLS endpoints to probe, list of dicts with `name`, `host` and `port` | `[]` |
|`wildfly_crypto_assessment_cert_expiry_warning_days`| Report certificates expiring within this many days | `90` |
|`wildfly_crypto_assessment_min_rsa_key_size`| Minimum RSA key size before a certificate is flagged | `3072` |
|`wildfly_crypto_assessment_min_ec_key_size`| Minimum EC key size before a certificate is flagged | `384` |
|`wildfly_crypto_assessment_cnsa2_deadline`| Date after which classical certificates are flagged (CNSA 2.0 exclusive use for web servers and cloud services) | `2033-01-01` |
|`wildfly_crypto_assessment_report_enabled`| Write report files on the controller | `True` |
|`wildfly_crypto_assessment_report_dir`| Controller directory for report files | `{{ lookup('env', 'PWD') }}/crypto_assessment` |
|`wildfly_crypto_assessment_report_formats`| Report formats to write: `json` (inventory), `markdown` (readiness report), `cbom` (CycloneDX 1.6 CBOM) | `['json', 'markdown', 'cbom']` |
<!--end argument_specs-->


Example Playbooks
-----------------

### Assess every WildFly host

```yaml
- name: "Assess WildFly cryptographic posture"
  hosts: wildfly
  roles:
    - role: middleware_automation.wildfly.wildfly_crypto_assessment
      vars:
        wildfly_crypto_assessment_report_dir: /var/tmp/pqc-reports
```

### Assess colocated instances

```yaml
- name: "Assess colocated instances"
  hosts: wildfly
  tasks:
    - name: "Assess instance {{ item.name }}"
      ansible.builtin.include_role:
        name: middleware_automation.wildfly.wildfly_crypto_assessment
      vars:
        wildfly_crypto_assessment_instance_name: "{{ item.name }}"
        wildfly_crypto_assessment_port_range_offset: "{{ item.offset }}"
      loop:
        - { name: instance1, offset: 0 }
        - { name: instance2, offset: 100 }
```

### Fail a pipeline when something can be hardened today

```yaml
    - name: "Gate on hardenable findings"
      ansible.builtin.assert:
        that: wildfly_crypto_assessment_report.summary.by_status.hardenable == 0
        fail_msg: "{{ wildfly_crypto_assessment_report.findings | selectattr('status', 'eq', 'hardenable') | map(attribute='message') | list }}"
```


License
-------

GPL2


Author Information
------------------

* [Ranabir Chakraborty](https://github.com/RanabirChakraborty)
