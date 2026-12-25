# Submission — Kubernetes and Amazon EKS

- **Student name:** LOU Chumdararith
- **Student ID:** e20220360
- **Learner Lab user name:** voclabs/user4518472=LOU_Chumdararith
- **Date completed:** 2026-12-25

---

# Part 1 — Kubernetes on my computer

## 1. Local cluster

![](images/01-local-cluster.png)

## 2. Version 1 in the browser

![](images/02-local-v1.png)

## 3. Self-healing

![](images/03-self-healing.png)

## 4. Version 2 in the browser

![](images/04-local-v2.png)

# Part 2 — Amazon EKS

## 5. EKS cluster

![](images/05-eks-cluster.png)

## 6. Image in ECR

![](images/06-ecr-image.png)

## 7. Nodes

![](images/07-eks-nodes.png)

## 8. Application on AWS

- **Web address:** `http://a68bc4811a0f94cbbb5a14a8ad051123-2070598159.us-east-1.elb.amazonaws.com:8080`
- **Tested by:** Room 20, Player 7 (7 of 7 tests)

![](images/08-load-balancer.png)

## 9. High availability

![](images/09-node-drain.png)

## Files

- [app/default.conf.template](app/default.conf.template)
- [app/Dockerfile](app/Dockerfile)
- [k8s/deployment.yaml](k8s/deployment.yaml)
- [k8s/service.yaml](k8s/service.yaml)

---

## Questions

1. The Deployment (through its ReplicaSet) made the new pod appear. It checks how many pods match the label `app: tickets-web` and compares that to `replicas: 3`. When I deleted `tickets-web-5cb8db48bc-df5lh`, it saw only 2 pods were left and started `tickets-web-5cb8db48bc-h9gp6` to get back to 3.
2. When I ran `kubectl scale`, I only changed the running cluster, not the YAML file. My `deployment.yaml` still said `replicas: 3`, so running `kubectl apply` put it back to 3. To keep 5 pods, I need to change `replicas: 3` to `replicas: 5` in `deployment.yaml`.
3. The `readinessProbe` checks `/whoami` on port 80 before Kubernetes sends any traffic to a new pod. So during the update, the new pods had to answer properly before the old ones were removed. That kept the site answering the whole time.
4. On my computer, `service.yaml` gave me a local address at `localhost` (port 8080/8085) through Docker Desktop. On AWS, the exact same `type: LoadBalancer` made EKS create a Classic Load Balancer with a public `.elb.amazonaws.com` DNS name.
5. In this lab I had to create and manage the EC2 worker nodes (`t3.medium` node group) and even drain one myself, whereas Fargate handled the servers for me in Lab 9. One big plus of Kubernetes is I can run the exact same YAML files on my laptop and on AWS (or another cloud) without rewriting them.

## Clean up

- [x] Application deleted with `kubectl delete -f k8s/`, and the load balancer is gone.
- [ ] Node group `tickets-nodes` deleted, then cluster `tickets-eks` deleted. *(Node group deleted; cluster was `DELETING`.)*
- [x] ECR repository `tickets-web` deleted.
- [ ] No EC2 instance is running.
- [ ] Local application deleted and the Docker Desktop cluster stopped.
