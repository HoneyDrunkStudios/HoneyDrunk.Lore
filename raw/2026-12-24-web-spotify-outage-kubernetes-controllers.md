---
source: "https://surfingcomplexity.blog/2026/12/19/spotify-incident-sep-29-2026/"
title: "Spotify Incident – Sep 29, 2026"
author: "Lorin Hochstein"
date_published: "2026-12-19"
date_clipped: "2026-12-24"
category: "DevOps & CI/CD"
source_type: "web"
additional_categories: ["Software Architecture"]
discovered_via: "https://tldr.tech/devops/2026-12-23"
---

# Spotify Incident – Sep 29, 2026

Back in September, Spotify experienced a significant outage. Last month, they posted a public incident writeup: [September 29 Outage Incident Report: What we learnt](https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt).

To understand this incident, I needed to learn a little bit more about Kubernetes. While most readers of this blog are probably familiar with Kubernetes, I’ll explain some of the basic concepts that helped me figure out what was going on here.

## A brief introduction to how Kubernetes works

To be extremely reductive, Kubernetes is a platform for running a collection of containers on a collection of compute nodes. To be even more reductive, Kubernetes really is just a bunch of loops that say, “how does the user want this *dealie* configured? How is the dealie actually configured? Oh, the *dealie*‘s current configuration doesn’t match what the user wants? I’ll go and fix that.” Except Kubernetes uses the term *resources* instead of dealies and *controllers* instead of loops. Also, “*how the user wants the dealie configured*” is usually expressed in YAML format.

Let’s make this more concrete. Imagine you want to run an nginx container (let’s say version 1.28). We’ll give this running container the name *nginx-demo*. With Docker, you’d just type the following and it would launch a new nginx container.

```shell
$ docker run --name nginx-demo nginx:1.28
```

With Kubernetes, what you do instead is you create a *resource specification* that says: “I want a running container using the nginx:1.27 container image”:

```shell
$ kubectl run nginx-demo --image nginx:1.28
```

Now, you might be thinking, “hey, that’s the same as docker!” But let’s dig into how that command actually works.

---

A brief aside: it turns out that Kubernetes doesn’t explicitly model compute resources all of the way down to the granularity of individual containers: there is no Container resource in Kubernetes. Instead, Kubernetes has a higher-level notion of a bundle of related containers, called a *Pod* resource. So, we’ll be talking about *pods* here. But the fact that a pod can container multiple containers isn’t germane to this particular incident, so all my examples will use a single container per pod to keep things simple.

---

When we issue that “kubectl run” command above, the kubectl tool [creates a Pod resource specification](https://github.com/kubernetes/kubernetes/blob/release-1.38/staging/src/k8s.io/kubectl/pkg/cmd/run/run.go#L612-L633), with a single container in it. We can replicate the behavior of the “kubectl run” command by using “kubectl create” to explicitly create a Pod resource specification. Here we’re passing what’s called a *Kubernetes manifest* to the kubectl command, which is a (YAML in this case) representation of the resource, which includes the spec.

```shell
$ cat <<EOF | kubectl create -f -
apiVersion: v1
kind: Pod
metadata:
  name: nginx-demo
spec:
  containers:
    - name: nginx-demo
      image: nginx:1.28
EOF
```

Once kubectl creates the pod resource, a Kubernetes controller that understands the pod resource will:

1. read the nginx-demo pod specification
2. conclude “there should be a container named nginx-demo currently running an nginx:1.28 image
3. check if there actually is an nginx-demo container running an nginx:1.28 image
4. conclude that no such container is currently running
5. launch a new container (the [containerd](https://containerd.io/) equivalent of the docker command above)

![](https://surfingcomplexity.blog/wp-content/uploads/2026/12/image-8.png?w=1024)

A resource controller continually inspects the state of a resource spec, compares it to the state of the world, and then takes actions on the world based on differences between the spec and the world.

## Controllers controlling controllers: ReplicaSets and Autoscaling

Your application can technically run as a single pod, and this is the sort of thing people sometimes do in their test environment. However, when you’re running in production, you pretty much always want to run multiple pods. This way, your application can handle more traffic, and it also provides fault tolerance: if one of your pods crashes for some reason (e.g., it gets scheduled onto bad hardware), then other pods will continue to take traffic.

In Kubernetes, a collection of identical pods is managed by a [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/) resource. With Kubernetes, you can assemble systems by having resource controllers modify the specs of other resource types, triggering actions by other controllers.

One of the important properties of a ReplicaSet specification is, unsurprisingly, the *number of replicas*. You can use kubectl to change the number of replicas, and Kubernetes will either spin up new pods or tear down existing pods so that the number of running pods matches the number of replicas you specified in the ReplicaSet resource. Specifically, the ReplicaSet controller will create or delete Pod resource specifications, and then the Pod controller will take action, as explained in the previous section.

I can create a replicaset of 3 nginx v1.28 pods by calling `kubectl create` and passing a manifest: a YAML representation of the ReplicaSet resource, with the relevant details in the spec.

```shell
$ kubectl create -f  - <<EOF
  apiVersion: apps/v1
  kind: ReplicaSet
  metadata:
    name: nginx-demo
  spec:
    replicas: 3
    selector:
      matchLabels:
        app: nginx-demo
    template:
      metadata:
        labels:
          app: nginx-demo
      spec:
        containers:
          - name: nginx
            image: nginx:1.28
EOF
```

The spec contains the number of replicas (3), as well as a pod resource template that the ReplicaSet controller will use when creating new pod resources. The controller needs some way to identify which running pods are associated with this resource. In the example above, it does that by looking for the “app=nginx-demo” metadata label on the containers. (The selector is how it determines which pods it is managing when it queries the state of the world, and the metadata in the template is how it specifies that these metadata labels should be applied to new pods that are created).

The data flow across the various specs and containers would look like this:

![](https://surfingcomplexity.blog/wp-content/uploads/2026/12/image-9.png?w=1024)

In the above example, a user creates a ReplicaSet resource specification. The ReplicaSet reads the spec and acts to realize it by creating three Pod specifications. The Pod controller acts to realize the individual Pod specifications by launching a container for each pod.

(Aside: the pod controller is a bit of a special case when it comes to Kubernetes controllers, in that it’s not referred to as a controller. Instead, it’s called [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/). But it behaves like any other Kubernetes controller in the sense that it compares Pod specs to the current state of the world, and takes actions if the world state doesn’t match the spec).

If you want the size of your replicaset to automatically adjust based on, say, the average CPU utilization of the pods, the way you do this in Kubernetes is to use an autoscaling resource, which is configured with whatever autoscaling policy you want (min replicas, max replicas, scaling metrics to use, thresholds to use). The controller of that resource will update the ReplicaSet spec to set the number of replicas. Kubernetes ships with one called the [HorizontalPodAutoscaler](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/), but you can also use a third-party one, such as [KEDA](https://keda.sh/).

Here’s how we could create an autoscaler for our nginx-demo replicaset, which has a min of replicas, a max of 5 replicas, and scales up on 80% CPU utilization.

```shell
$ kubectl create -f - <<EOF
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-demo-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: ReplicaSet
    name: nginx-demo
  minReplicas: 2
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 80
EOF
```

With autoscaling involved, our chain of resource specs and controllers looks like this.

![](https://surfingcomplexity.blog/wp-content/uploads/2026/12/image-11.png?w=1024)

Note that the HorizontalPodAutoscaler only modifies the ReplicaSet resource (adjusting the number of replicas), it doesn’t create or delete it.

## Deployments and ArgoCD

In practice, nobody works directly with ReplicaSet resources. That’s because a ReplicaSet resource is designed for managing a homogeneous set of pods: they’re all running the same container image versions. That means if we want to deploy a new version, we have to create an a new replicaset with the new container image version, and eventually delete the old replicaset. Unsurprisingly, Kubernetes ships with a resource that automates this process: the [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) resource.

If you update the image version on your Deployment resource, the Deployment controller will bring up a new replicaset where all of the pods in it run the new version, and will tear down the replicaset containing the pods with the older version. The Deployment resource spec is a superset of the ReplicaSet resource spec, so we can literally just change the kind from `ReplicaSet` to `Deployment` to create our deployment.

```shell
$ kubectl create -f  - <<EOF
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: nginx-demo
  spec:
    replicas: 3
    selector:
      matchLabels:
        app: nginx-demo
    template:
      metadata:
        labels:
          app: nginx-demo
      spec:
        containers:
          - name: nginx
            image: nginx:1.28
EOF
```

Deployment has some additional fields that let you control the behavior when you update the image version on the Deployment spec. For example, there’s a [Strategy](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy) field that controls the timing of when old pods get torn down.

If we wanted to replace our existing nginx pods with nginx version 1.30, we can update the existing resource using the `kubectl patch` command.

```shell
$ kubectl patch deployment nginx-demo \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","image":"nginx:1.30"}]}}}}'
```

When we use Deployment resources with HorizontalPodAutoscaler (HPA), we have the HPA manage the Deployment’s replicas instead of the ReplicaSet’s replicas, because otherwise the Deployment and HPA controllers are going to fight over the value of the ReplicaSet’s replicas.

That means that typical usage looks like this:

![](https://surfingcomplexity.blog/wp-content/uploads/2026/12/image-17.png?w=1024)

In the example above, a user updating the Deployment spec’s container image versions when there’s a new version to deploy, which triggers the Deployment controller to create and destroy ReplicaSet resources.The HorizontalPodAutoscaler controller updates the Deployment spec’s replicas when the replicaset should be upscaled or downscaled. The Deployment controller updates the ReplicaSet spec with the new replicas count, resulting in the ReplicaSet controller creating or deleting pod resource.

Now, in practice, users don’t directly modify deployment specs using *kubectl*. Instead, they use some sort deployment system that modifies the spec on their behalf. Spotify uses [Argo CD](https://argoproj.github.io/cd/) as part of their deployment system. Argo CD implements their system using, you guessed it, a Kubernetes controller, which it calls the [Argo CD Application Controller](https://argo-cd.readthedocs.io/en/stable/operator-manual/server-commands/argocd-application-controller/). The corresponding resource is called an [Application](https://argo-cd.readthedocs.io/en/stable/user-guide/application-specification/). The Application spec points to a git repo that contains either a Deployment manifest, or (more commonly) a shorter representation that can be used to generate the manifest, such as a [Helm](https://helm.sh/) chart or [Kustomize](https://kustomize.io/) manifests. (I don’t know what approach Spotify uses).

If we stored the actual Deployment manifest, we’d have a YAML file (maybe `nginx-deployment.yaml`) with the same content we used for creating our Deployment above.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
      - name: nginx
        image: nginx:1.28
```

Then, to deploy version 1.30, we’d just edit the last line of the file, commit the change, and push it up to the git repository.

![](https://surfingcomplexity.blog/wp-content/uploads/2026/12/image-14.png?w=1024)

With ArgoCD, users push changes to git, which lead to ArgoCD’s Application controller updating Deployment specs

There’s one last thing we need to mention before we can discuss the details of the Spotify outage. ArgoCD ships with an alternative to the Deployment resource, called an [Argo Rollout](https://argoproj.github.io/rollouts/). The linked page describes the kinds of things you can do with Argo Rollouts that you can’t do with Deployments, it’s not clear to me which ones that Spotify was taking advantage of.

Here’s what the Argo Rollout equivalent of our simple Deployment manifest looks like. Note how it’s basically identical except for a change in the `apiVersion` and `kind` fields, and that it also requires a `strategy` field.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: nginx-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
        - name: nginx
          image: nginx:1.28
  strategy:
    canary: {}
```

ArgoCD works with both Deployment resources and Argo Rollout resources. The Spotify incident involved migrating some of their apps from Deployment specs to ArgoRollout specs. Which means the final picture for the impacted apps actually looks like this:

![](https://surfingcomplexity.blog/wp-content/uploads/2026/12/image-18.png?w=1024)

## The incident

With those details in mind, we can now turn our attention to the details of the [incident writeup](https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt). The incident involved the unexpected interaction of two separate changes around deployment.

From what I can gather, these are the sentences that refer to the first change:

> The first change affected how our test environments are configured (e.g. testing runs fewer instances, and omits some automated health checks)…
>
> one rollout changed the type of the deployed workloads (from Kubernetes Deployment to Argo Rollout)…
>
> This only happened under certain conditions: the affected services needed to use Argo Rollouts but also have a testing environment.

My best guess here is that some services with testing environments were intentionally migrated from Kubernetes Deployments to Argo Rollouts as part of a change to make certain operational changes to the test environment. I wish they had provided more detail here: I can’t tell from the writeup *why* this change involved moving to Argo Rollouts, since the example changes (instance count, health check config) don’t sound like the kinds of things that are related to Argo Rollouts in particular.

These sentences refer to the second change:

> The second change affected how we compute the difference between the current state and a desired new state, so that we can perform a deployment…
>
> The second changed which configuration parameters are excluded from the automated diff.

My best guess for this change is that it was a modification to the Application spec that involved [diffing customization](https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/). ArgoCD lets you say “when checking to see if a spec matches the state of the world, ignore certain fields even if they are different.”

For example (taken right from the [Argo CD docs](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/#respect-ignore-differences-configs)) , you may want to tell Argo CD: “when you get the Deployment resource spec from git, ignore the *replicas* field. This is because the number of replicas is managed by the autoscaler, not by whatever happens to be in the file in git”.

This is illustrated in the example below, where the ArgoCD Application Controller determines the Deployment spec from git, including a *replicas* value of 3, which is just a static value.

However, the current value of replicas of the actual Deployment is ***10*,** because the autoscaler has increased the number of replicas over time due to load.

![](https://surfingcomplexity.blog/wp-content/uploads/2026/12/image-19.png?w=1024)

In this case, you want the autoscaler’s change to take precedence over the ArgoCD Application Controller’s when it comes to the *replicas* field. So you can configure the controller to simply not make changes to the replicas field at all. You’d do so by adding an *ignoreDifferences* section to the Application spec, for example:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-demo
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
  syncPolicy:
    syncOptions:
      - RespectIgnoreDifferences=true
```

Now, note how the `spec.ignoreDifferences` field above specifies the ***kind*** of the resource that has a field that’s being ignored. If you changed from Deployment to Argo Rollouts, you’d need to change this as well.

Based on the above, here’s my speculation about what happened.

My guess is that the first change described went through first, which changed some of the workloads from Kubernetes Deployment to Argo Rollouts. Since we know the change alone did not break things, that means that either the relevant Application specs were updated so that the `ignoreDifferences.kind` was updated to use Rollouts

```yaml
spec:
  ignoreDifferences:
    - group: argoproj.io  # <-- changed here
      kind: Rollout       # <-- changed here
      jsonPointers:
        - /spec/replicas
```

Or, possibly, it was using wildcards so no change was needed:

```yaml
spec:
  ignoreDifferences:
    - group: "*"
      kind: "*"
      jsonPointers:
        - /spec/replicas
```

Either way, when the second change came along, it modified the Application resource in such a way that it only ignored replicas on Deployment resources:

```yaml
spec:
  ignoreDifferences:
    - group: apps       # <-- doesn't ignore replicas
      kind: Deployment  # <-- for Rollouts!
      jsonPointers:
        - /spec/replicas
        ... # other changes
```

And so now we’re in the scenario where the ArgoCD Application Controller is going to always scale the Rollout resource to what it is statically configured to, which happens to be *minReplicas*. The effect is that the Application Controller pegged the size of the replicaset to the minimum number of pods configured for the service. A control loop has gone out of control, with disastrous consequences.

## Yet another victim of saturation

Continually downscaling a service is a recipe for saturation, and that’s what happened to one of Spotify’s critical services, one that is necessary to keep people logged in.

The failure mode also made recovery more difficult because the downtime increased the load when the service came back up. Here I’ll just quote directly from the writeup:

> The re-issuing of access tokens (which we use to authorize requests from the client) after downtime causes significant increases in load, even with best practices like client backoffs. This overwhelmed the remaining instances, causing those to fail. Combined with an erroneous reconciliation loop that lowered the number of instances, the system kept failing instead of scaling up and recovering automatically. The first attempt to manually scale up did not sufficiently account for this increase; at the start of recovery, the login system handled 200 times more traffic than before the incident to serve the backlog of users with missing access tokens.

## Report ends on a high note

The report has some great contributing factors listed, and I particularly appreciated that the “changes we’re making” have a lot of content on improving how to deal with future incidents when they happen, rather than focused solely on prevention. This was clearly a tough incident to respond to, and Spotify is working on making response conditions better. I hope more teams follow their lead.
