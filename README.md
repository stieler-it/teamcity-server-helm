Helm chart to deploy TeamCity server into a Kubernetes cluster.

This chart includes some hardcoded values for our purpose and probably needs some modification to work in other environments.

How to install & upgrade
--

Checkout the repo and cd to the directory, then:

    helm upgrade --install --namespace teamcity -f chitai4.values.yaml teamcity-server . 

Replace chitai4.values.yaml with your environment specific variables.


Upgrading TeamCity
--

Back up the data directory and the external database before upgrading to a new major version (e.g. 2026.2 to 2026.3).
TeamCity may then ask to confirm the data upgrade in the browser; the authentication token is in the server log.

Upgrading the chart to 2.0.0
--

- The pod runs as non-root (1000:1000) with all capabilities dropped. An existing data directory, in particular a
  hostPath volume, must be writable for that user. To run as root, override both `runAsUser` and `runAsNonRoot` in
  `podSecurityContext`.
- `autoscaling` was removed and `replicaCount` is limited to 1, because TeamCity servers can't share a data directory
  without a multinode setup.
- The PVC created by the chart is kept on `helm uninstall`.
- Kubernetes 1.20 or newer is required.
