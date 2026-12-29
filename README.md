# Alexey Siotanov

**Application Security Engineer | Open Source Security Researcher**

I work on the security and reliability of open-source software, combining fuzzing, static analysis and manual code review. I investigate crashes and suspicious code paths, identify their root causes, report defects to upstream projects and propose patches where appropriate.

My main research interests are memory safety, input handling, error handling and software supply chain security.

## Open source contributions

### [389 Directory Server](https://github.com/389ds/389-ds-base)

Research on a C-based LDAP server, with a focus on memory safety and error handling.

- Reported a memory leak in `send_specific_attrs()`: [Issue #7702](https://github.com/389ds/389-ds-base/issues/7702), fixed upstream in [PR #7883](https://github.com/389ds/389-ds-base/pull/7883) and backported across multiple release branches.
- Identified incorrect operator precedence in `snmp_collator_start()`: [Issue #7701](https://github.com/389ds/389-ds-base/issues/7701), fixed upstream in [PR #7891](https://github.com/389ds/389-ds-base/pull/7891).
- Identified a stack buffer overflow during phonetic UTF-8 processing using libFuzzer and AddressSanitizer: [Issue #8289](https://github.com/389ds/389-ds-base/issues/8289) · [My proposed fix #8290](https://github.com/389ds/389-ds-base/pull/8290).

### [cAdvisor](https://github.com/google/cadvisor)

Static analysis of cAdvisor as a Kubernetes dependency.

- Reported a potential nil pointer dereference in `GetContainerSpec()`: [Issue #3993](https://github.com/google/cadvisor/issues/3993) · [My proposed fix #3994](https://github.com/google/cadvisor/pull/3994).

### [CEL-Go](https://github.com/cel-expr/cel-go)

Static analysis of the CEL-Go expression evaluation library used by Kubernetes.

- Reported potentially unsafe nil handling in `ProtoAsValue()`: [Issue #1798](https://github.com/cel-expr/cel-go/issues/1798) · [My proposed fix #1799](https://github.com/cel-expr/cel-go/pull/1799).

### Research portfolio

[**Security Research Portfolio**](https://github.com/siotanov/security-research-portfolio) — a detailed register of public findings, patch submissions and upstream fixes.

[All my issues](https://github.com/search?q=author%3Asiotanov&type=issues) · [All my pull requests](https://github.com/search?q=author%3Asiotanov&type=pullrequests)

## Technical focus

| Area | Tools and methods |
| --- | --- |
| Fuzzing | libFuzzer, AFL++, C/C++ fuzz harness development |
| Static analysis | Svace, manual source code review |
| Crash analysis | AddressSanitizer, Clang, root cause analysis |
| Languages | C/C++, Go (code auditing), Python |
| Environment | Linux, Git |
