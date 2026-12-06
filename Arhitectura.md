# Arhitectura clusterului din laborator

![Schema clusterului din laboratorul CKA: kubectl vorbește doar cu kube-apiserver, care este singurul care scrie în etcd; scheduler, controller-manager și agenții de nod își citesc și scriu starea prin apiserver](https://raw.githubusercontent.com/wiki/claudiu-mihai/cka/images/arhitectura-lab.svg)

Un singur lucru de reținut: **totul trece prin kube-apiserver**. Doar el scrie în etcd, iar scheduler-ul,
controller-manager-ul, kubelet-ul și kube-proxy își citesc și își scriu starea tot prin el. Când ceva nu merge,
întrebarea e care verigă din lanț s-a rupt.

Culorile arată rolul: albastru = plan de control, chihlimbar = date, verde = agent de nod, roz = rețea.
Clusterul kind rulează pe mașina podman `cka`. Cele două VM-uri lima sunt un cluster separat, doar pentru kubeadm.

## Componente, simptome și scenarii

| Componentă | Port / unde | Simptom când se strică | Scenarii |
|---|---|---|---|
| kube-apiserver | `:6443` · static pod | `kubectl` primește connection refused; fără API folosești `crictl` pe nod | 02 |
| etcd | `:2379` client, `:2380` peer · `/var/lib/etcd` | apiserver nu pornește dacă `--etcd-servers` arată spre 2380 | 06, 02 |
| kube-scheduler | `:10259` · static pod | poduri Pending, NODE `<none>`, fără evenimente | 28, 04, 20 |
| kube-controller-manager | `:10257` · static pod | Deployment fără ReplicaSet sau ReplicaSet fără poduri, fără evenimente | 29 |
| kubelet | `:10250` · serviciu systemd | nod NotReady; `203/EXEC` înseamnă binar greșit | 01, 31, 21, 11 |
| kube-proxy | DaemonSet · ConfigMap `kube-proxy` | Service cu endpoints, dar ClusterIP nu răspunde | 30, 15, 05 |
| calico-node | DaemonSet · pod CIDR `192.168.0.0/16` | NetworkPolicy ignorate sau default-deny care blochează DNS | 13, 32 |
| CoreDNS | `:53` UDP și TCP · kube-system | `bad address`, `nslookup` eșuează | 03, 32 |
| pods | namespace-urile tale | `describe pod` → Events, apoi `logs --previous` | 27, 04, 16, 19 |
| VM-uri lima | `cka-cp`, `cka-w1` · context `cka-vm` | kubeadm init, join și upgrade 1.34 → 1.35 | 25, 26 |

Vezi și [Tips](Tips#unde-te-uiți-când-ceva-e-stricat) pentru tabelul simptom → primele comenzi,
și [Teorie](Teorie) pentru conceptele din spatele fiecărei componente.
