# Falco Custom Rules — Temporary Script Execution (T1059.004)

Overview
--------

This repository contains custom Falco rules to detect creation and execution of temporary scripts (e.g. using `mktemp` and `bash`) typically placed under `/tmp`. The rules aim to catch the T1059.004 (Bash) technique where an attacker creates a transient script and executes it to run code.

What this detects
------------------

- Creation of temporary script files under `/tmp` (via `mktemp` or similar).
- Subsequent execution of those scripts using `bash`, `sh` or other shells.
- Pattern examples that trigger detection: creating a file in `/tmp` and invoking `bash` on it.

Included files
--------------

- `values.yaml`: configuration and rule payloads used in this repository. Inspect this file to see the concrete rule definitions or parameters used in your environment.

Usage
-----

1. Install Falco on your host or use a Falco-enabled container.
2. Add the custom rule(s) to Falco's rules directory or reference them directly with the `-r` option. For example, on a Linux host:

```
# copy your custom rules to Falco's local rules file
sudo cp values.yaml /etc/falco/falco_rules.local.yaml

# run Falco using the local rules file (for testing)
sudo falco -r /etc/falco/falco_rules.local.yaml
```

If Falco was installed with Helm, apply the `values.yaml` configuration with Helm instead (adjust the namespace if needed):

```
helm upgrade falco falcosecurity/falco -n falco -f values.yaml
```

3. To reproduce the behavior locally (on a Linux test host/container), you can create and execute a temporary script:

```
tmp=$(mktemp /tmp/tmp.XXXXXX.sh)
echo 'echo hello-from-temp' > "$tmp"
bash "$tmp"
rm -f "$tmp"
```

This sequence (create temp script + execute it) is the activity the rule(s) aim to detect.

Loki and Grafana note
----------------------

References to Loki in this repo are informational: in our lab we have deployed an observability stack using Loki and Grafana to collect and visualise Falco alerts. Loki/Grafana are not required for the Falco rules to work — they are simply part of our lab monitoring setup.

Testing and next steps
----------------------

- Verify the rule triggers using a controlled test (see the reproduction example above).
- If you use a centralized logging/alerting stack (Loki, Elasticsearch, etc.), forward Falco alerts to that system to enable dashboards and alerting.
- Tune rule conditions (paths, process names, users) in `values.yaml` to reduce false positives in your environment.

Contact
-------

If you need help adapting the rules to your environment or integrating with your observability stack, open an issue or contact the author.
