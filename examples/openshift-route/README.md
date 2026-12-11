# Restore LDAP access through the OpenShift router

Tomcat and JMS30Admin connect to the private Route hostname on port 443. The Route passes TLS through to the `mq-ldap` Service on its `ldaps` port (636). The NetworkPolicy lets the OpenShift router namespaces reach the directory pod on TCP 3636. The pod presents the directory certificate. [OpenShift passthrough Routes](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/ingress_and_load_balancing/routes)

From the private repository root, select the directory cluster and check which Route points to the Service. Use the project from your existing work overlay.

```sh
oc config current-context
ns=mq-directory
oc -n "$ns" get route -o custom-columns='NAME:.metadata.name,HOST:.spec.host,SERVICE:.spec.to.name,TLS:.spec.tls.termination'
```

## If the Route is already managed

If your work overlay or the platform team already owns the passthrough Route, the policy needs one entry in the existing `resources:` list in `overlays/work/kustomization.yaml`.

```yaml
  - ../../cross-cluster/openshift-router
```

Set `network_dir=cross-cluster/openshift-router` for the apply commands below. This directory contains just the `mq-ldap-from-router` NetworkPolicy.

## If the work overlay should own the Route too

Copy the two networking files to your private overlay. Use `cp -n` to preserve any site edits if you rerun these commands.

```sh
network_dir=overlays/ldap-route
mkdir -p "$network_dir"
cp -n examples/openshift-route/*.yaml "$network_dir/"
```

In `overlays/ldap-route/route.yaml`, set `spec.host` to the exact private DNS name on the signed certificate. Use the existing Route name if you are adopting it. Carry over any Route labels or annotations your platform uses to select the private router. The certificate must also cover `mq-ldap.<directory-project>.svc` for the pod's readiness check.

Include the new directory in the existing `resources:` list in `overlays/work/kustomization.yaml`.

```yaml
  - ../ldap-route
```

## Apply and check

Commit the selected files and the work overlay change in your private deployment repository so future syncs include them. The commands below restore just the networking resources you selected.

```sh
oc -n "$ns" apply --dry-run=server -k "$network_dir" &&
  oc -n "$ns" apply -k "$network_dir"
oc -n "$ns" describe networkpolicy mq-ldap-from-router
```

For the Route, `oc -n "$ns" describe route mq-ldap` shows the hostname and the router that admitted it. Substitute the actual Route name. From the MQ workstation, use `ldaps://<route-host>:443/<existing-directory-base>` in JMS30Admin and run `DISPLAY Q(your-known-alias)`. Seeing the queue properties confirms the path through the router.

If the temporary `mq-ldap-router-test` policy still exists, inspect it with `oc -n "$ns" get networkpolicy mq-ldap-router-test -o yaml`. NetworkPolicy permissions add together. Retire the old test rule when the permanent rule is in place, then repeat the lookup to confirm the intended access.
