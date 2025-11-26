<img src="../Images/Dashboard.png">


**MicroK8s** ကို **WSL Ubuntu** ပေါ်မှာ **Install** လုပ်ရုံသာမက **Deployment** တစ်ခုပါ **အောင်မြင်စွာ ဖန်တီး** ပြီး **Kubernetes Dashboard** ကိုပါ စနစ်တကျ ကြည့်ရှုနိုင်ပြီ ဖြစ်ပါတယ်!

ဒီ Dashboard Output ဟာ **Kubernetes Concept** တွေကို လေ့လာဖို့အတွက် **အကောင်းဆုံး Starter Kit** ဖြစ်ပါတယ်။

---

## ၁။ Dashboard Output ကို ရှင်းလင်းချက် (Concepts များ)

သင်ပို့လိုက်တဲ့ ပုံထဲက **Workloads** ကဏ္ဍမှာ သင် **MicroK8s** ကို စမ်းသပ်ထားတဲ့ အဓိက **Kubernetes Objects (Elements)** သုံးခုကို ရှင်းရှင်းလင်းလင်း တွေ့ရပါတယ်:

### A. Deployments (ဖြန့်ချမှု)

* **Name:** `my-web-app` (သင်ဖန်တီးထားသော Application နာမည်)
* **Images:** `nginx`
* **Pods:** `1/1`
    * **အဓိပ္ပာယ်:** သင်ဟာ **NGINX Web Server** ကို သုံးပြီး **`my-web-app`** ဆိုတဲ့ Application တစ်ခုကို **Deployment** အဖြစ် ဖန်တီးလိုက်ပါပြီ။ ဒီ Deployment က **Pod (Container) တစ်ခု** ပဲ Run ဖို့ သတ်မှတ်ထားပါတယ်။

### B. Pods (ကွန်တိန်နာများ)

* **Name:** `my-web-app-79f97645b9t8t` (Deployment က အလိုအလျောက် ပေးတဲ့ နာမည်)
* **Images:** `nginx`
* **Status:** `Running`
* **Node:** `winzawhtoo`
    * **အဓိပ္ပာယ်:** သင့်ရဲ့ **WSL Host** (winzawhtoo) ပေါ်မှာ **NGINX Container** ကို **Pod** အဖြစ် **အောင်မြင်စွာ Run နေပြီ** ဖြစ်ပါတယ်။

### C. Replica Sets (မိတ္တူများ)

* **Pods:** `1/1`
    * **အဓိပ္ပာယ်:** **Deployment** ကနေ သတ်မှတ်ထားတဲ့အတိုင်း **Pod အရေအတွက် (၁ လုံး)** ကို **ထိန်းညှိပေးနေတဲ့** စနစ် (Replica Set) လည်း **အလုပ်လုပ်နေပါတယ်**။ ဒီ Pod သာ Down သွားရင် **Replica Set** က အလိုအလျောက် **Pod အသစ်** တစ်လုံးကို ပြန်ဖန်တီးပေးပါလိမ့်မယ်။

---

## Explaining ####

**Kubernetes** ရဲ့ **Workloads** အမျိုးအစားများ ကို **အသေးစိတ်** ရှင်းပြပေးပါ့မယ်။ ဒါတွေဟာ **Canonical (Infra/OS)** နယ်ပယ်မှာ **Application တွေကို စီမံခန့်ခွဲရာမှာ အရေးပါဆုံးသော Concepts များ** ဖြစ်ပါတယ်။

---

## 🚀 Kubernetes Workloads အမျိုးအစားများ

**Workload** ဆိုတာ **Kubernetes** Cluster ပေါ်မှာ **Application** တွေ၊ **Job** တွေနဲ့ **Daemon (Service)** တွေကို **ဘယ်လို Run ရမလဲ** ဆိုတာကို သတ်မှတ်ပေးတဲ့ **Configuration** (Object) တွေ ဖြစ်ပါတယ်။

| Workload အမျိုးအစား | အဓိပ္ပာယ် နှင့် ရည်ရွယ်ချက် | အသေးစိတ် ရှင်းလင်းချက် |
| :--- | :--- | :--- |
| **1. Pods** | **Kubernetes ရဲ့ အသေးဆုံး စီမံခန့်ခွဲနိုင်သော Unit**။ | **Container တစ်ခု** (သို့) **အတူတကွ အလုပ်လုပ်ရမယ့် Containers အများအပြား** ကို **Network** နဲ့ **Storage** ကို Share လုပ်ပြီး **Wrapper** (အကာအရံ) အဖြစ် ထည့်သွင်းထားပါတယ်။ Pod တွေဟာ **Ephemeral** (ယာယီ) ဖြစ်ပြီး၊ ပြိုကျရင် အလိုအလျောက် ပြန်ဖန်တီးမပေးပါဘူး (Deployment/ReplicaSet က လုပ်ပေးသည်)။ |
| **2. Deployments** | **Stateless Application** တွေ (ဥပမာ- Web Servers) အတွက် **Standard Way**။ | **Pod တွေ ဘယ်နှစ်ခု Run ရမလဲ** (Replica Count)၊ ဘယ် **Image** သုံးရမလဲ ဆိုတာ သတ်မှတ်ပေးပါတယ်။ **Rollout** (Version အသစ် တင်ခြင်း) နဲ့ **Rollback** (Version အဟောင်း ပြန်သွားခြင်း) ကို စီမံခန့်ခွဲပေးပါတယ်။ |
| **3. Replica Sets** | **Deployment** ရဲ့ **အောက်ခံ Layer**။ | သတ်မှတ်ထားတဲ့ **Pod အရေအတွက်** (Replicas) ကို **အမြဲတမ်း ပြည့်မီနေစေဖို့** (Maintain) လုပ်ပေးပါတယ်။ Deployment တစ်ခု ဖန်တီးလိုက်တာနဲ့ **Replica Set** တစ်ခုကို **အလိုအလျောက်** ဖန်တီးပေးပါတယ်။ |
| **4. Stateful Sets** | **Stateful Application** တွေ (ဥပမာ- Database တွေ) အတွက်။ | **Pod တစ်ခုချင်းစီ** ကို **တည်ငြိမ်တဲ့ Identity** (Unique Name) နဲ့ **Persistent Storage** (သေချာတဲ့ Storage) တွေ ပေးပါတယ်။ **Orderly Deployment** (စီနီယာစဉ်အလိုက် တက်/ဆင်းခြင်း) ကို အာမခံပါတယ်။ |
| **5. Daemon Sets** | **Cluster ရဲ့ Node တိုင်း** မှာ **Pod တစ်ခုစီ** (One-per-Node) သာ Run ဖို့အတွက်။ | **Monitoring Tool များ**၊ **Logging Agent များ** (ဥပမာ- Fluentd) သို့မဟုတ် **Network Plugin များ** ကို Node တိုင်းမှာ သွင်းဖို့အတွက် အသုံးပြုပါတယ် (Node စောင့်ကြည့်ရေးလုပ်ငန်းများ)။ |
| **6. Jobs** | **တစ်ကြိမ်သာ လုပ်ဆောင်မယ့် Task** တွေ (One-time Task) အတွက်။ | အလုပ်တစ်ခု (ဥပမာ- Script တစ်ခု) ကို စတင် Run ပါမယ်။ အလုပ်ပြီးသွားရင် **Pod က အောင်မြင်စွာ ရပ်တန့်သွားပါတယ်** (Deployment လိုမျိုး အမြဲတမ်း Run နေဖို့ မလိုအပ်ပါ)။ |
| **7. Cron Jobs** | **အချိန်ဇယားအတိုင်း လုပ်ဆောင်မယ့် Task** တွေအတွက်။ | **Linux ရဲ့ Cron** လိုမျိုးပဲ၊ **သတ်မှတ်ထားတဲ့ အချိန်** (ဥပမာ- နေ့တိုင်း ည ၁၂ နာရီ) မှာ **Job** တစ်ခုကို **အလိုအလျောက် စတင် Run** စေပါတယ် (ဥပမာ- Database Backup လုပ်ခြင်း)။ |
| **8. Replication Controllers** | **Replica Set** ရဲ့ **Original Version** (အဟောင်း)။ | **Replica Set** ရဲ့ လုပ်ဆောင်ချက်အတိုင်းပဲ **Pod အရေအတွက်ကို ထိန်းညှိပေးပါတယ်**။ **Deployment** က **Replica Set** ကို ပိုသုံးတာကြောင့် **Replication Controller** ကို ယခုအခါ သုံးခဲပါတယ် (ဒါပေမယ့် Dashboard မှာ ရှိနေနိုင်သည်)။ |

---

## ၃။ Workload Status ၏ အဓိပ္ပာယ်

သင်၏ Dashboard မှာ မြင်ရတဲ့ **Workload Status** ဆိုတာဟာ **Deployments, Pods, Replica Sets** စတာတွေရဲ့ **လက်ရှိ အခြေအနေ** ကို **Overall Summary** အနေနဲ့ ပြသထားတာ ဖြစ်ပါတယ်။

* **Running:** အောင်မြင်စွာ Run နေသော Object အရေအတွက်။
* **Failed/Error:** ပြဿနာရှိနေသော Object အရေအတွက်။

**အချုပ်အားဖြင့်:** **Kubernetes** ရဲ့ **Power** ဟာ ဒီ **Workloads** တွေကို သုံးပြီး **Web App** ကနေ **Database** အထိ၊ **အမြဲတမ်း Service** ကနေ **Scheduled Job** အထိ စနစ်တကျ စီမံခန့်ခွဲနိုင်စွမ်းပဲ ဖြစ်ပါတယ်။
