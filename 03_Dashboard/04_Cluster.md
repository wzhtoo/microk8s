# Access Control (RBAC) နဲ့ Cluster Management

ဒီ **Concepts** တွေဟာ **Canonical** ရဲ့ **Enterprise Infrastructure** မှာ **လုံခြုံရေး** နဲ့ **စီမံခန့်ခွဲမှု** အတွက် **အခြေခံအကျဆုံး** အရာများ ဖြစ်ပါတယ်။

## 🔒 Cluster Management & Access Control (RBAC)

### ၁။ Namespaces (စနစ်ခွဲခြားမှုများ)

* **အဓိပ္ပာယ်:** **Kubernetes Cluster** တစ်ခုအတွင်းမှာ **Resources တွေကို အုပ်စုခွဲပြီး စီမံခန့်ခွဲနိုင်ဖို့** (Isolation) သုံးတဲ့ **Virtual Cluster များ** ဖြစ်ပါတယ်။
* **ရည်ရွယ်ချက်:** **Testing Environment**၊ **Production Environment** စတာတွေကို **သီးခြားစီခွဲ** ပြီး **Resource** နဲ့ **Access** တွေကို ခွဲခြားထိန်းချုပ်ဖို့ပါ။

<img src="../Images/space.png">

    * **`default`**: User Applications တွေအတွက် ပုံမှန်အားဖြင့် သုံးတဲ့ **Namespace**။
    * **`kube-system`**: **Kubernetes System Components** တွေ (ဥပမာ- API Server, Scheduler) Run ဖို့အတွက် **Reserved Namespace**။
    * **`kube-public` / `kube-node-lease`**: Cluster အတွင်းက **Internal System Communication** အတွက် သုံးပါတယ်။

### ၂။ Nodes (ဆာဗာများ)

* **အဓိပ္ပာယ်:** **Kubernetes Cluster** ကို ဖွဲ့စည်းထားတဲ့ **Physical** (သို့မဟုတ်) **Virtual Machine (VM)**။
* **ရည်ရွယ်ချက်:** **Pods** တွေ Run ဖို့အတွက် **CPU, RAM, Storage** စတဲ့ **Resources** တွေကို ပေးအပ်ဖို့ပါ။

<img src="../Images/nodes.png">

    * **Name:** `winzawhtoo`
    * **အခြေအနေ:** **`Ready`** True (အလုပ်လုပ်ဖို့ အသင့်ရှိသည်)။
    * **Capacity:** **CPU 6 Cores** နှင့် **Memory 15.49 Gi** (Gigabytes) ရှိပါတယ်။
    * **Usage:** လက်ရှိ **CPU 0.75%** သာ အသုံးပြုပြီး **Memory 1.70%** သာ သုံးနေတာကြောင့် **Resources လုံလောက်ပါတယ်**။

### ၃။ Service Accounts (ဝန်ဆောင်မှု အကောင့်များ)

* **အဓိပ္ပာယ်:** **လူတွေ** (Users) အတွက် မဟုတ်ဘဲ၊ **Pods / Applications** တွေက **Kubernetes API** ကို **ချိတ်ဆက်ဖို့** အတွက် သုံးတဲ့ **Identity** (အထောက်အထား)။
* **ရည်ရွယ်ချက်:** **Pod** တစ်ခုဟာ **API Server** နဲ့ စကားပြောဖို့ လိုအပ်ရင် (ဥပမာ- Pod အသစ် ဖန်တီးဖို့) ဒီ **Service Account** ကို သုံးပြီး **Authentication** ဝင်ပါတယ်။

<img src="../Images/account.png">

    * **`default`**: **Namespace** တိုင်းမှာ **Default** အနေနဲ့ ပါလာတဲ့ **Service Account**။

### ၄။ Roles / Cluster Roles (အခွင့်အရေးများ)

* **အဓိပ္ပာယ်:** **ဘယ်သူ/ဘယ် Application** က **ဘယ် Resources** တွေကို **ဘာတွေ လုပ်ခွင့်ရှိတယ်** (Permission) ဆိုတာ သတ်မှတ်တဲ့ စာရင်း။
    * **Role**: **Namespace တစ်ခုတည်း** အတွင်းမှာသာ အကျိုးသက်ရောက်သော **Permission** များ။
    * **Cluster Role**: **Cluster တစ်ခုလုံး** မှာ (Namespace အားလုံး) အကျိုးသက်ရောက်သော **Permission** များ။

<img src="../Images/role.png">

    * **`coredns` / `calico-node`**: Cluster ရဲ့ **Networking** နဲ့ **DNS** လိုမျိုး **System Service** တွေ လုပ်ဆောင်နိုင်ဖို့ **လိုအပ်တဲ့ အခွင့်အရေးများ** ကို သတ်မှတ်ထားခြင်း။

### ၅။ Role Bindings / Cluster Role Bindings (အခွင့်အရေး ချိတ်ဆက်မှုများ)

* **အဓိပ္ပာယ်:** **Role** (အခွင့်အရေး စာရင်း) ကို **User** (သို့မဟုတ်) **Service Account** (အသုံးပြုသူ) နဲ့ **ချိတ်ဆက်ပေးတဲ့** Object။
    * **Role Binding**: **Namespace တစ်ခုတည်း** မှာ Role ကို User နဲ့ ချိတ်ဆက်ပေးခြင်း။
    * **Cluster Role Binding**: **Cluster Role** ကို **Cluster တစ်ခုလုံး** မှာ User နဲ့ ချိတ်ဆက်ပေးခြင်း။

<img src="../Images/bindings.png">

    * **`microk8s-admin`**: **MicroK8s** ကို **Cluster Admin** အဖြစ် လုပ်ဆောင်နိုင်ဖို့ **MicroK8s** က ဖန်တီးပေးတဲ့ **Binding**။
    * **`kubernetes-dashboard`**: Dashboard က **Cluster Data** တွေကို **ဖတ်ရှုနိုင်ဖို့** လိုအပ်တဲ့ **Binding**။

---

## 📌 အခြား ခေါင်းစဉ်များ (Next Steps)

* **Events**: Cluster မှာ **ဖြစ်ပျက်ခဲ့တဲ့ အရာများ** (ဥပမာ- Pod တစ်ခု စတင်ခြင်း၊ Error ဖြစ်ခြင်း) ရဲ့ **Historical Record** များ။
* **Network Policies**: **Pods** တွေ **ဘယ်သူနဲ့ စကားပြောခွင့်ရှိတယ်** ဆိုတာကို **Firewall Rule** လိုမျိုး သတ်မှတ်ပေးခြင်း။
* **Persistent Volumes (PVs)**: **Cluster** မှာ ရှိတဲ့ **Physical Storage** (ဥပမာ- Local Disk, Cloud Disk) ကို ကိုယ်စားပြုသော Object (PVC က တောင်းဆိုသည်)။
