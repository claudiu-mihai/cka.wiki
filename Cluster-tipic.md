# Un cluster Kubernetes tipic

![Schema unui cluster Kubernetes de producție: trei noduri de control în spatele unui load balancer, etcd în cluster Raft, workeri care se scalează orizontal și două căi de trafic, API-ul pentru administratori și aplicațiile pentru utilizatori](https://raw.githubusercontent.com/wiki/claudiu-mihai/cka/images/cluster-tipic.svg)

Laboratorul ([Arhitectura](Arhitectura)) are un singur nod de control. Un cluster de producție repetă aceleași componente, dar le face redundante.

## Ce se schimbă față de laborator

- **Trei noduri de control** în spatele unui load balancer API (VIP `:6443`, health check pe `/readyz`). `kubectl`, kubelet și kube-proxy vorbesc cu VIP-ul, nu cu un nod anume.
- **etcd stacked**: câte un membru pe nod de control, Raft pe `:2380`. Cvorumul e 2 din 3, deci clusterul rezistă la pierderea unui nod. Dacă pierzi 2 membri, nu mai există cvorum și scrierile se opresc. Vezi [Etcd](Etcd).
- **Scheduler și controller-manager**: rulează pe toate trei, dar doar unul e lider (leader election).
- **Workeri**: se adaugă orizontal. Fiecare are kubelet, kube-proxy, CNI și containerd.
- **Două căi de trafic**: administratorii intră prin API LB, utilizatorii prin LB-ul aplicațiilor (`type: LoadBalancer`) și ingress controller.
- **Din afara clusterului**: registry pentru imagini, storage prin CSI (PV/PVC) și rețeaua de poduri (CNI).

## Unde te uiți când ceva nu merge

| Situație | Unde te uiți |
|---|---|
| Un nod de control cade | etcd mai are cvorum? `etcdctl endpoint health` pe celelalte, vezi [Etcd](Etcd) |
| Nod nou în cluster | `kubeadm token create --print-join-command`, apoi `kubeadm join` (scenariul 25) |
| Upgrade | întâi nodurile de control, apoi workerii, cu `drain` și `uncordon` (scenariul 26) |
| Pod Pending fără evenimente | scheduler: leader election sau manifest stricat (scenariul 28) |

Pentru conceptele din spatele fiecărei componente vezi [Teorie](Teorie).
