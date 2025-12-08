# CKS Solutions

---

## Table of Contents

- [Question 1](#question-1)
- [Question 2](#question-2)
- [Question 3](#question-3)
- [Question 4](#question-4)
- [Question 5](#question-5)
- [Question 6](#question-6)
- [Question 7](#question-7)
- [Question 8](#question-8)
- [Question 9](#question-9)
- [Question 10](#question-10)
- [Question 11](#question-11)
- [Question 12](#question-12)
- [Question 13](#question-13)
- [Question 14](#question-14)
- [Question 15](#question-15)
- [Question 16](#question-16)

---

## Question 1

### Context

You must resolve issues that a CIS Benchmark tool found for the kubeadm provisioned cluster 

### Task

    ● Fix all issues via configuration and restart the affected components to ensure the new settings take effect.

    ● Fix all of the following violations that were found against the kubelet:

    ● The cluster uses the Docker Engine as its container runtime. If needed, use the docker command to troubleshoot running containers 

    ● Ensure that the `anonymous-auth` argument is set to `false` 

    ● Ensure that the `-authorization-mode` argument is not set to `AlwaysAllow` 

    ● Use Webhook authentication/authorization where possible. 

    ● Fix all of the following violations that were found against etcd: 

    ● Ensure that the `-client-cert-auth argument` is set to true. 


### Solution

1- If asked in the question go the required node by ssh with below command: 

```bash
Ssh node01
```

1- To start with you can run `watch crictl ps` to see which components are not running or having issues. For example if kubelet is not working: 

2- On that node, fix the `kubelet`  

3- Edit the `kubelet config` file and change/replace the line as shown below in the code `vim /var/lib/kubelet/config.yaml` 

4- anonymous: 

    enabled: true #Delete this 

    enabled: false #Replace by this 

5- authorization: 

    mode: AlwaysAllow #Delete this 

    mode: Webhook #Replace by this 

6- Now restart the kubelet service using below command

```bash
systemctl restart kubelet 
```

7- To see what all issues are present based on benchmark run -  

```bash
kube-bench run --targets master 
```

8- Below will be the example output which will show the failures or issues 

![alt text](image.png)

---