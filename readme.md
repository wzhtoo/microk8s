# MicroK8s Learning Journey on WSL (Windows Subsystem for Linux)

**မင်္ဂလာပါခင်ဗျာ!**

Canonical (Ubuntu) ရဲ့ Infrastructure နှင့် OS ပရောဂျက်များအတွက် Technical Foundation ကို ဒီ Repository မှာ **MicroK8s** (Kubernetes ရဲ့ Lightweight ဗားရှင်း) ကို **Windows Subsystem for Linux (WSL)** ပေါ်တွင် လက်တွေ့တပ်ဆင်ပြီး လေ့လာခဲ့တဲ့ Step-by-Step မှတ်တမ်းများ ပါဝင်ပါတယ်။


## Project Setup

ဒီ Project ကို စတင်လေ့လာဖို့အတွက် အောက်ပါ Tools များ လိုအပ်ပါတယ်:

1.  **Windows PC**
2.  **WSL (Ubuntu 20.04/22.04)**
3.  **MicroK8s (Canonical ၏ Kubernetes)**

### MicroK8s Install အဆင့်များ

```bash
# 1. MicroK8s ကို Install လုပ်ခြင်း
sudo snap install microk8s --classic

# 2. Status စစ်ဆေးပြီး Ready ဖြစ်သည်အထိ စောင့်ခြင်း
microk8s status --wait-ready

# 3. MicroK8s Group ထဲသို့ User ကို ထည့်သွင်းခြင်း (sudo မပါဘဲ run ရန်)
sudo usermod -a -G microk8s $USER
newgrp microk8s
````

## Core Concepts

ကျွန်တော်တို့ လေ့လာခဲ့သော **Kubernetes** ၏ အဓိက Components များ ကို အောက်ပါအတိုင်း ခွဲခြားထားပါတယ်:

### I. Workloads (Application Running)

| Concept | ရည်ရွယ်ချက် |
| :--- | :--- |
| **Pods** | Kubernetes ရဲ့ အသေးဆုံး Container Unit။ |
| **Deployments** | Stateless Application တွေအတွက် Standard Way (Version Control, Rollout)။ |
| **Replica Sets** | Pod အရေအတွက်ကို အမြဲတမ်း ထိန်းထားပေးသည်။ |
| **Stateful Sets** | Database လိုမျိုး Data မပျက်စီးအောင် ကိုင်တွယ်သော Application များ။ |

### II. Services & Networking

| Concept | ရည်ရွယ်ချက် |
| :--- | :--- |
| **Services** | Pod များကို Internal သို့မဟုတ် External မှ ချိတ်ဆက်ပေးသည်။ |
| **NodePort** | Node ၏ Port တစ်ခုမှ External Access ပေးသည်။ |
| **Ingress** | Single IP မှ Multiple Apps များကို Host Name သို့မဟုတ် Path ဖြင့် ခွဲခြားပေးသော Layer 7 Router။ |

### III. Config, Storage & Management

| Concept | ရည်ရွယ်ချက် |
| :--- | :--- |
| **ConfigMaps / Secrets** | Application ၏ Configuration နှင့် Sensitive Data များကို ခွဲထုတ်၍ သိမ်းဆည်းသည်။ |
| **Persistent Volume Claims (PVCs)** | Pod များက Storage ကို တောင်းဆိုခြင်း။ |
| **Cluster Roles / Bindings** | Application များ၏ လုံခြုံရေး (RBAC) ကို စီမံခန့်ခွဲသည်။ |
| **Custom Resource Definitions (CRDs)** | Kubernetes ကို Networking Solution (Calico) လိုမျိုး အသစ်သော Object များဖြင့် ချဲ့ထွင်သည်။ |

Cloud Native နည်းပညာနဲ့ Container Orchestration နယ်ပယ်ကို စိတ်ဝင်စားသူများ အတူတူ လေ့လာကြပါစို့!
