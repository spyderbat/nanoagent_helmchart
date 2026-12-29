# nanoagent_helmchart
Public Nano Agent Helm Chart repository



Default settings that can be altered in Values.yaml



|Parameter| 	Parameter from values.yaml	 | Default State	 | Default Value (if enabled) | Details                                                                                                                                                                                                          |
|---------|------------------------------|----------------|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|CPU resource request| 	requests: cpu               | 	N/A	          | 100m                       |                                                                                                                                                                                                                  |
|CPU resource limit| 	limits: cpu     | 	N/A	          | 6000m                      |
|Memory resource request| 	requests: memory            | 	N/A           | 	512Mi                     |                                                                                                                                                                                                                  |
|Memory resource limit| 	limits: memory	| N/A	                               | 2048Mi         |                                                                                                                                                                                                                  |
|Priority class	| priorityClassDefault	        | enabled: false | 	1000                      |                                                                                                                                                                                                                  |
|Namespace	| namespaceSpyderbat	          | enabled: true	 | spyderbat                  |                                                                                                                                                                                                                  |
|Omit Envionment | OMITENVIRONMENT | | "no" | "no" emit all environment variables. "everything" omits all environment variables and "allbutredacted" uses our rules to encrypt variables that look like they contain secrets and emit only those for analysis. |
|AWS Secrets Manager | aws:secretsmanager:enabled | | false | Whether to use AWS SM integration to retrieve agent registration code. |
|AWS Secrets Manager | aws:secretsmanager:rolearn| | ""| The arn of the role for the eks spyderbat service account to assume|
|AWS Secrets Manager | aws:secretsmanager:secretarn| | "" | the arn of the secret that the pods will attempt to mount to read the registration code from.|


To configure access via a proxy you can add additional parameters to the Helm command line:

```
--set nanoagent.httpproxy=http://123.123.123.123:2/ --set nanoagent.httpsproxy=http://123.123.123.123:2/
```


To set the resource limits additional parameters like there can be added to the Helm command line.  We recommend 3-5% of the resources on a node as a limit

```
--set resources.limits.cpu=2000m --set resources.limits.memory=8192M
```

A readonly service account can be used instead of the read/write one.   This can be enabled by setting serviceAccount.readonly to true and then using spyderbat-cluster-readonly in serviceAccount.role.   Doing this will prevent kubernetes "actions" from being functional, killing a pod with guardian will not function properly.



# Recording kubectl exec and workload changes

With `k8sAudit.enabled`, the chart runs a validating admission webhook that records who runs `kubectl exec`,
`attach` and `port-forward`, and who reaches a kubelet through `nodes/proxy`. It never blocks a request
itself. It runs as a StatefulSet, `spyderbat-snoot`, whose only API permission is `get` on the `default`
namespace.

It also records who creates Deployments, StatefulSets, DaemonSets, ReplicaSets, ReplicationControllers, Jobs,
CronJobs and Pods, or changes their pod template, with the images. This has a webhook and a StatefulSet of its own,
both called `spyderbat-snoot-workloads`, so that it cannot affect the exec webhook. It is always `Ignore`, with a
timeout of 1 second. The settings below apply to both, except `failurePolicy` and `timeoutSeconds`.

The webhook needs a CA of its own, used for nothing else. Create one with ECDSA P-384:

```
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-384 -sha384 -nodes -days 3650 \
  -subj "/CN=spyderbat-snoot CA" -addext basicConstraints=critical,CA:TRUE \
  -addext keyUsage=critical,keyCertSign -keyout ca.key -out ca.crt

--set k8sAudit.enabled=true --set-file k8sAudit.ca.cert=ca.crt --set-file k8sAudit.ca.key=ca.key
```

Or put `ca.crt` and `ca.key` in a Secret in the release namespace and set `k8sAudit.ca.existingSecret`.
Keys must be ECDSA P-384 or P-521, or RSA of 3072 bits or more.

|Parameter|Default|Details|
|---|---|---|
|k8sAudit.failurePolicy|Ignore|What the API server does when it cannot reach the exec webhook. `Ignore` runs the request without a record. `Fail` refuses it.|
|k8sAudit.replicas|2|For each of the two StatefulSets. Replicas are spread over nodes and updated one at a time.|
|k8sAudit.timeoutSeconds|3|How long the API server waits for the exec webhook.|
|k8sAudit.identity.provider|""|Look up the cloud user behind a record: `oci`, `aws`, or empty for none. This sends names and email addresses to Spyderbat.|
|k8sAudit.identity.regions|[]|Required with a provider. One region for `oci`. For `aws`, every region where people call STS.|
|k8sAudit.ca.previousCert|""|A CA certificate that is still trusted, for rolling over to a new CA.|

`identity` needs access for the `spyderbat-snoot` service account:

- `oci`: an OKE enhanced cluster, and this policy in the root compartment:

  ```
  Allow any-user to inspect users in tenancy where all {request.principal.type = 'workload', request.principal.cluster_id = '<cluster OCID>', request.principal.namespace = '<release namespace>', request.principal.service_account = 'spyderbat-snoot'}
  ```
- `aws`: an EKS Pod Identity association with `cloudtrail:LookupEvents`, `iam:GetUser` and `iam:ListUserTags` in the
  account your users belong to.

To roll over to a new CA, upgrade with the new `cert` and `key` and the old certificate in `previousCert`.
When the pods have restarted, upgrade again without `previousCert`.

To turn the webhook off at once, for example if `Fail` is blocking requests, delete the
ValidatingWebhookConfiguration: `kubectl delete validatingwebhookconfiguration spyderbat-snoot`. The
next `helm upgrade` puts it back. To turn off only the workload records, delete `spyderbat-snoot-workloads` instead.

`k8sAudit` does not support `aws.secretsmanager`.

# To update this and get it hosted live.

1. Update the version of Chart.yaml
1. Commit and push the updates
1. In the nanoagent_helm repo, git pull and run ```make update```
1. Review the changes and then git push
