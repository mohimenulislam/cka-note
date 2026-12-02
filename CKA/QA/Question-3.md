**Question 3: Prepare the System for Kubernetes**

**Complete these tasks to prepare the system for Kubernetes:**

**Set up cri-dockerd.**

**Install the Debian package: `~/cri-dockerd_0.3.9.3-0.ubuntu-jammy_amd64.deb` using `dpkg`.**

**Enable and start the `cri-docker` service.**

**Configure the following system parameters:**

**`net.bridge.bridge-nf-call-iptables = 1`**

**`net.ipv4.ip_forward = 1`**

**`net.bridge.bridge-nf-call-ip6tables = 1`**

**`net.netfilter.nf_conntrack_max = 131072`**

---
Answer

## ✅ Part 1: cri-dockerd setup করা

এখানে তোমাকে Docker Engine কে Kubernetes runtime হিসেবে ব্যবহার করার জন্য cri-dockerd install করতে হবে।

👉 Kubernetes-এর built-in dockershim removed হয়েছে। তাই Docker Engine ব্যবহার করতে cri-dockerd লাগে।
কাজগুলো:

`.deb` package install করতে হবে

Service enable করতে হবে

Service start করতে হবে 

## ✅ Part 2: System parameters configure করা (sysctl)

এগুলো networking related kernel settings, যা Kubernetes networking ঠিকভাবে কাজ করার জন্য দরকার।

সেট করতে হবে:
```ini
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.netfilter.nf_conntrack_max = 131072
```
---
## 🧪 Exam Environment Simulation (Home Lab Setup)

**Step 1: Step 1: cri-dockerd install**

```bash
wget https://github.com/Mirantis/cri-dockerd/releases/download/v0.3.4/cri-dockerd_0.3.4.3-0.ubuntu-focal_amd64.deb
```

**Step 2: Install (Home Lab)**
```bash
sudo dpkg -i cri-dockerd_0.3.4.3-0.ubuntu-focal_amd64.deb
```
✅ Exam Step: Install the provided Jammy package
```bash
sudo dpkg -i ~/cri-dockerd_0.3.9.3-0.ubuntu-jammy_amd64.deb
```
---
✅ Service Enable + Start (VERY IMPORTANT — EXAM STEP)
🧩 Step 1: systemd reload
```bash
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
```
🧩 Step 2: Enable service
```bash
sudo systemctl enable cri-docker.service
```
🧩 Step 3: Start socket and service
```bash
sudo systemctl enable --now cri-docker.socket
sudo systemctl enable --now cri-docker.service  
```
🔍 Step 4: Verify
```bash
systemctl status cri-docker.service
systemctl is-enabled cri-docker.service
```
---
🔥 Next Part: System Parameters (Question এর 2nd Half)
🧩 Step 5: Load required kernel modules
```bash
sudo modprobe br_netfilter
sudo modprobe nf_conntrack
```
🧩 Step 6: Configure sysctl
```bash
sudo vi /etc/sysctl.conf
```
📄 Paste this:
```ini
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.netfilter.nf_conntrack_max = 131072
```
🧩 Step 7: Apply
```bash
sudo sysctl --system
```
🔍 Final Verification
```bash
sysctl net.ipv4.ip_forward
sysctl net.bridge.bridge-nf-call-iptables net.ipv4.ip_forward net.bridge.bridge-nf-call-ip6tables net.netfilter.nf_conntrack_max
```
👉 Expected output:
```text
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.netfilter.nf_conntrack_max = 131072
```
---
🧹 Lab Cleanup
> শুধু practice lab-এ cleanup করবে। Kubernetes যদি cri-dockerd ব্যবহার করে, এই commands চালালে workload disruption হতে পারে।
🧩 Step 1: Stop services
```bash
sudo systemctl stop cri-docker.socket
sudo systemctl stop cri-docker.service
```
🧩 Step 2: Disable services
```bash
sudo systemctl disable cri-docker.service
sudo systemctl disable cri-docker.socket
```
🧩 Step 3: Purge package
```bash
sudo dpkg --purge cri-dockerd
```
🔍 Verify again:
```bash
dpkg -l | grep cri-dockerd
```
🧩 Step 4: Extra cleanup
শুধু manually তৈরি করা lab files অবশিষ্ট থাকলে remove করবে।
```bash
sudo rm -f /etc/systemd/system/cri-docker.service
sudo rm -f /etc/systemd/system/cri-docker.socket
sudo rm -f /usr/bin/cri-dockerd
sudo systemctl daemon-reload
```
🔍 Step 5: Final check
```bash
systemctl status cri-docker.service
```
👉 Expected:
```text
Unit cri-docker.service could not be found.
```
> Package cleanup করলে sysctl settings আগের অবস্থায় ফিরে যায় না।
Official documentation: Kubernetes Container Runtimes | Mirantis cri-dockerd
