# Cloud Lab 9 Submission — Amazon ECS

- **Student name:** LOU Chumdararith
- **Student ID:** e20220360
- **Learner Lab user name:** voclabs/user4518472=LOU_Chumdararith
- **Build environment used:** EC2 instance (`ecs-build-instance`, `i-0039146f18033987e`)
- **ALB DNS name:** `ecs-demo-alb-1316572218.us-east-1.elb.amazonaws.com`
- **Date completed:** 2026-12-23

---

## 1. Image in ECR

![](images/01-ecr-image.png)

## 2. Target group health

![](images/02-target-health.png)

## 3. ECS service

![](images/03-ecs-service.png)

## 4. Load balancer

![](images/04-load-balancer.png)

## 5–6. Application in two Availability Zones

![](images/05-app-zone-a.png)

![](images/06-app-zone-b.png)

## Application files

- [app/app.py](app/app.py)
- [app/Dockerfile](app/Dockerfile)

---

## Questions

1. First comes `docker login` to sign in to my private ECR repo, then `docker build` to turn my `Dockerfile` and app into a local image. Next is `docker tag` to give that image the full ECR repo address and `:latest` tag. Last is `docker push` to upload it to ECR.
2. The ECR repository is where I store the Docker image. The task definition is the blueprint that tells ECS which image, CPU, memory, port, and IAM role to use. A task is one running copy of that blueprint, and the service keeps 2 tasks running and hooks them up to my load balancer.
3. If I opened `http://<task-public-IP>:5000` straight in my browser, it would time out because `ecs-task-sg` blocks port 5000 from everyone except `alb-sg`. That's safer than opening port 5000 to the whole internet because traffic has to go through the load balancer first instead of hitting my containers directly.
4. Fargate runs containers without giving you EC2 instances to manage, so there's no instance ID to register in the target group. Instead, each task gets its own private IP address (like `172.31.3.101` and `172.31.35.230` in my lab), so the target group has to use IP addresses.
5. I didn't stop one of the tasks during the lab, but since my service is set to 2 desired tasks, ECS would notice only 1 is running and start a new task to replace it.

## Clean up

- [ ] ECS service and cluster deleted.
- [ ] Load balancer and target group deleted.
- [ ] Cloud9 environment (or EC2 build instance) deleted.
- [ ] ECR repository deleted.
- [ ] Security groups `ecs-task-sg` and `alb-sg` deleted.
