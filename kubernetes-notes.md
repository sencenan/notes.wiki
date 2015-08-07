- pod
  - has unique ip
  - has template
  - 1 or more containers in pod
  - 0 or more volumes
    - volumes can be private to a container
    - or shared across containers in a pod
  - a set of pods forms: an app, a service, or a layer
  - has labels: can be used to select a set of pods
  - has annotations: k-v map

- kubelet
  - kubernetes' node agent
  - restart failed containers

- replication controller
  - restarts failed machine or pods
  - creates pod from templates

- service
  - a set of pods that forms a service
  - defined using label selector
  - DNS cluster add-on
  - assign each service a DNS name

- namespace
  - teamDental vs teamXXX?
  - all names are unique under its namespace
  - UID is always unique