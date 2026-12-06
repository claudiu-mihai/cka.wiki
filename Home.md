# CKA lab

Laborator local de pregătire pentru examenul CKA (Kubernetes v1.35): cluster kind pe podman, VM-uri lima pentru
kubeadm și 32 de scenarii în stilul examenului, cu verificare automată. Codul și scenariile sunt în
[repo](https://github.com/claudiu-mihai/cka). README-ul explică cum pornești laboratorul.

## Pentru învățat
- [Arhitectura](Arhitectura): schema clusterului din laborator, cu simptome și scenarii
- [Cluster tipic](Cluster-tipic): cum arată un cluster de producție, cu 3 noduri de control
- [Teorie](Teorie): conceptele pe tot curriculumul și *de ce* funcționează așa
- [Tips](Tips): setup-ul din primele minute ale examenului, tabelul „unde te uiți când ceva e stricat", path-uri
- [Etcd](Etcd): backup și restore (etcdctl vs etcdutl în 3.6)
- [RBAC](RBAC): roluri, binding-uri, `auth can-i`, CSR
- [Taints & tolerations](Taints-and-Tolerations)

## Despre laborator
- [Design](Design): intenție, abordare, structura unui scenariu
- [Plan](Plan): planul de implementare
