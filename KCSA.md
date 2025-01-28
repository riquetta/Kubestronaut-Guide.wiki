# Important note

We have meticulously chosen the most relevant references aligned with the certification domains and competencies outlined on the official [CNCF certification page](https://training.linuxfoundation.org/certification/kubernetes-and-cloud-native-security-associate-kcsa/). Following these references will streamline your research efforts and help you locate the content necessary for studying specific domain subjects. 
We hope you find this guide enjoyable and that it proves valuable on your KCSA journey!"


# Study Guide References


**Domains & Competencies**<br />

- **Overview of Cloud Native Security - 14%**<br />

[The 4Cs of Cloud Native Security](https://kubernetes.io/docs/concepts/security/overview/#:~:text=The%204C's%20of%20Cloud%20Native%20security%20are%20Cloud%2C%20Clusters%2C%20Containers,practice%20for%20securing%20software%20systems.)<br />
[Cloud Provider and Infrastructure Security](https://kubernetes.io/docs/concepts/security/overview/#cloud)<br />
[Controls and Frameworks](https://kubernetes.io/docs/reference/access-authn-authz/)<br />
[Isolation Techniques](https://kubernetes.io/docs/concepts/security/multi-tenancy/#isolation)<br />
[Artifact Repository and Image Security](https://kubernetes.io/docs/concepts/containers/images/)<br />
[Workload and Application Code Security](https://kubernetes.io/docs/concepts/security/overview/#code)<br />

Additional References:<br />
https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html<br />
https://docs.docker.com/develop/security-best-practices/<br />

- **Kubernetes Cluster Component Security - 22%**<br />

[API Server](https://kubernetes.io/docs/concepts/security/controlling-access/)<br />
[Controller Manager](https://kubernetes.io/docs/concepts/architecture/)<br />
[Scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)<br />
[Kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/)<br />
[Container Runtime](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)<br />
[KubeProxy](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-proxy/)<br />
[Pod](https://kubernetes.io/docs/concepts/security/pod-security-standards/)<br />
[Etcd](https://kubernetes.io/docs/concepts/overview/components/#etcd)<br />
[Container Networking](https://github.com/kubernetes/design-proposals-archive/blob/main/network/networking.md)<br />
[Client Security](https://kubernetes.io/docs/concepts/security/security-checklist/)<br />
[Storage](https://kubernetes.io/docs/concepts/storage/)<br />

Additional References:<br />
https://kubernetes.io/docs/reference/command-line-tools-reference/<br />
https://kubernetes.io/docs/reference/scheduling/<br />
https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/<br />

- **Kubernetes Security Fundamentals - 22%**<br />

[Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)<br />
[Pod Security Admissions](https://kubernetes.io/docs/concepts/security/pod-security-admission/)<br />
[Authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)<br />
[Authorization](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)<br />
[Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)<br />
[Isolation and Segmentation](https://kubernetes.io/docs/concepts/security/multi-tenancy/)<br />
[Audit Logging](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)<br />
[Network Policy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)<br />

Additional References:<br />
https://kubernetes.io/docs/concepts/security/<br />


- **Kubernetes Threat Model - 16%** (_References below_)<br />

Kubernetes Trust Boundaries and Data Flow<br />
Persistence<br />
Denial of Service<br />
Malicious Code Execution and Compromised Applications in Containers<br />
Attacker on the Network<br />
Access to Sensitive Data<br />
Privilege Escalation<br />

Additional References:<br />
[kubernetes/community](https://github.com/kubernetes/community/tree/master/sig-security)<br />
[Threat Modelling: Securing Kubernetes Infrastructure & Deployments - Rowan Baker](https://www.youtube.com/watch?v=_T-5QhZieH8)<br />
https://kubernetes.io/docs/concepts/architecture/control-plane-node-communication/<br />
https://www.docker.com/ja-jp/static/five-container-development-security-risks-and-how-to-prevent-them.pdf<br />
https://kubernetes.io/docs/concepts/security/rbac-good-practices/<br />
https://kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/<br />


- **Platform Security - 16%**<br />


[Supply Chain Security](https://www.cncf.io/blog/2022/04/12/a-map-for-kubernetes-supply-chain-security/)<br />
[Image Repository](https://cheatsheetseries.owasp.org/cheatsheets/Kubernetes_Security_Cheat_Sheet.html)<br />
[Observability](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-usage-monitoring/)<br />
[Service Mesh](https://linkerd.io/what-is-a-service-mesh/)<br />
[PKI](https://kubernetes.io/docs/setup/best-practices/certificates/)<br />
[Connectivity](https://kubernetes.io/docs/concepts/cluster-administration/networking/)<br />
[Admission Control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)<br />

Additional References:<br />
(https://kubernetes.io/docs/concepts/security/security-checklist/#images)<br />



- **Compliance and Security Frameworks - 10%**<br />


[Compliance Frameworks](https://www.aquasec.com/cloud-native-academy/kubernetes-in-production/kubernetes-security-best-practices-10-steps-to-securing-k8s/)<br />
[Threat Modelling Frameworks](https://www.youtube.com/watch?v=_T-5QhZieH8)<br />
[Supply Chain Compliance](https://www.cncf.io/blog/2022/04/12/a-map-for-kubernetes-supply-chain-security/)<br />
[Automation and Tooling](https://landscape.cncf.io/guide)<br />

Additional References:<br />
[CIS K8S](https://www.cisecurity.org/benchmark/kubernetes)<br />
[Kubernetes Compliance Considerations](https://www.redhat.com/en/topics/containers/compliance)
