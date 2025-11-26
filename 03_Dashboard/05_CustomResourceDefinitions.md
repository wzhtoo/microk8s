# Custom Resource Definitions (CRDs)

ဆိုတာဟာ **Canonical** လိုမျိုး **Cloud Provider** တွေနဲ့ **Operator** တွေကို ဖန်တီးသူတွေအတွက် **မရှိမဖြစ် Tool** တစ်ခု ဖြစ်ပါတယ်။

## ⚙️ Custom Resource Definitions (CRDs)

### ၁။ CRD ၏ အဓိပ္ပာယ်နှင့် ရည်ရွယ်ချက်

* **အဓိပ္ပာယ်:** **Kubernetes** ကို **Extension** လုပ်ခြင်း (ချဲ့ထွင်ခြင်း)။ **Kubernetes** မှာ **Default** ပါဝင်တဲ့ **Deployment, Pod, Service** စတဲ့ **Object** တွေအပြင် **ကိုယ်ပိုင် Resource အမျိုးအစားအသစ်များ** ကို ထည့်သွင်းသတ်မှတ်ခြင်း ဖြစ်ပါတယ်။
* **ရည်ရွယ်ချက်:** **Third-party Application** (ဥပမာ- Database, Networking Solution) တွေကို **Kubernetes Native** (Kubernetes အစိတ်အပိုင်းလို) **စီမံခန့်ခွဲနိုင်ဖို့** အတွက် ဖြစ်ပါတယ်။

### ၂။ CRD များ (Networking Solutions)

<img src="../Images/definition.png">

ပုံ အရ တွေ့ရတဲ့ **CRD** တွေဟာ **MicroK8s** မှာ **Default** သွင်းထားတဲ့ **CNI (Container Network Interface) Plugin** ဖြစ်တဲ့ **Calico** နဲ့ သက်ဆိုင်ပါတယ်။

| CRD Name | Group | အဓိပ္ပာယ် နှင့် အရေးပါပုံ |
| :--- | :--- | :--- |
| **BGP Configuration** | `crd.projectcalico.org` | **Border Gateway Protocol (BGP)** ကို စီမံခန့်ခွဲခြင်း။ **Large-Scale** နဲ့ **Hybrid Cloud Networking** တွေအတွက် **Routing Rule** များကို သတ်မှတ်ပေးပါတယ်။ |
| **BGP Peer** | `crd.projectcalico.org` | **BGP** အသုံးပြုမယ့် **Network Device** တွေကို သတ်မှတ်ပေးခြင်း (External Router/Switch တွေနဲ့ ချိတ်ဆက်ဖို့)။ |
| **Calico Node Status** | `crd.projectcalico.org` | **Calico Network Plugin** ရဲ့ **Node တိုင်း** မှာရှိတဲ့ **Health** နဲ့ **Current State** တွေကို **Kubernetes Native Object** အဖြစ် သိမ်းဆည်းခြင်း။ |
| **Global Network Policy** | `crd.projectcalico.org` | **Network Policies** တွေကို **Namespace** မခွဲဘဲ **Cluster တစ်ခုလုံး** မှာ **Global Rule** အဖြစ် **တစ်ပြိုင်နက်တည်း** သတ်မှတ်ပေးခြင်း။ |

### ၃။ CRD ကို အဘယ်ကြောင့် လေ့လာသင့်သလဲ (Canonical Connection)

**Canonical** ဟာ **Cloud Infrastructure** ကို **"Charmed Operators"** လို့ခေါ်တဲ့ **Automation Logic** တွေနဲ့ **Deploy** လုပ်ပါတယ်။

* **Operator** တွေဟာ **Database** (သို့မဟုတ်) **Monitoring System** လိုမျိုး **Application အသစ်** တွေကို **Kubernetes** ပေါ်မှာ စီမံခန့်ခွဲဖို့အတွက် **CRD** တွေကို **အရင်ဆုံး ဖန်တီးပြီး** မှ **Operator** ကို Run ကြပါတယ်။
* **CRD** ကို နားလည်မှသာ **Charmed Kubernetes** နဲ့ **Charmed OpenStack** လိုမျိုး **Enterprise Solutions** တွေရဲ့ **Automation Architecture** ကို ပိုပြီး နက်နက်နဲနဲ နားလည်နိုင်ပါလိမ့်မယ်။