# MicroK8s Dashboard Services

<img src="../Images/Screen.png">

ဒီပုံဟာ **MicroK8s Dashboard** က **Services** ကဏ္ဍကို ပြသနေတာဖြစ်ပြီး၊ **Networking** နဲ့ပတ်သက်တဲ့ **Kubernetes Object** တွေကို **အောင်မြင်စွာ ဖန်တီး** ပြီးသား ဖြစ်ကြောင်း အတည်ပြုနိုင်ပါတယ်။

-----

## 🌐 Dashboard (Services) Output ရှင်းလင်းချက်

သင့်ရဲ့ Dashboard မှာ **Service နှစ်ခု** ကို တွေ့ရပါတယ်:

### ၁။ `my-web-app` Service (သင်ဖန်တီးထားသော Web App)

| Field | တန်ဖိုး | အဓိပ္ပာယ် |
| :--- | :--- | :--- |
| **Name** | `my-web-app` | သင်၏ NGINX Web Application ကို **ချိတ်ဆက်ပေးမယ့် Service**။ |
| **Type** | `NodePort` | ဒီ Service ကို **Cluster ရဲ့ Node IP** နဲ့ **သတ်မှတ်ထားသော Port** မှတစ်ဆင့် **ပြင်ပကနေ ဝင်ရောက်နိုင်ပြီ** လို့ ဆိုလိုပါတယ်။ |
| **Cluster IP** | `10.152.183.54` | **Cluster အတွင်း** မှာသာ အသုံးပြုနိုင်တဲ့ **Internal Virtual IP** (ပြင်ပက ချိတ်လို့မရပါ)။ |
| **Internal Endpoints** | `my-web-app:80 TCP` | Cluster အတွင်းမှာရှိတဲ့ **Pods** တွေက ဒီ Service ကို **Port 80** ကနေ ချိတ်ဆက်နိုင်တယ်။ |
| **External Endpoints** | `- :31333 TCP` | ဒါဟာ **အရေးကြီးဆုံးအချက်** ပါ။ **NodePort** အမျိုးအစား ဖြစ်တဲ့အတွက်၊ သင့်ရဲ့ **WSL Ubuntu Node** ရဲ့ **IP Address** ကို **Port 31333** ကနေ **ဝင်ရောက်နိုင်ပြီ** လို့ ဆိုလိုပါတယ်။ |

### ၂။ `kubernetes` Service (System Default)

  * **Type:** `ClusterIP`
  * **အဓိပ္ပာယ်:** ဒါဟာ **Kubernetes Cluster** ကိုယ်တိုင်ရဲ့ **API Server** ကို ချိတ်ဆက်ဖို့အတွက် **System Default Service** တစ်ခု ဖြစ်ပါတယ်။ (Cluster အတွင်းက Component တွေသာ သုံးသည်)။

-----

## 💡 နောက်တစ်ဆင့်: Web App ကို Browser ဖြင့် ဝင်ကြည့်ခြင်း

### Step A: WSL Node ရဲ့ IP Address ကို ရှာဖွေခြင်း

**MicroK8s** ကို Run နေတဲ့ **WSL Ubuntu** ရဲ့ **IP Address** ကို ရှာဖွေရပါမယ်။ Terminal မှာ အောက်ပါ Command ကို ရိုက်ပါ:

```bash
ip addr show eth0 | grep "inet\b" | awk '{print $2}' | cut -d/ -f1
```

  * *(ဒီ Command က သင့်ရဲ့ WSL Ubuntu ရဲ့ IP Address ကို ထုတ်ပေးပါလိမ့်မယ် (ဥပမာ: `172.19.0.4`)*

### Step B: Browser ဖြင့် ဝင်ရောက်ခြင်း

သင်ရလာတဲ့ **IP Address** နဲ့ **NodePort** နံပါတ် **`31333`** ကို ပေါင်းပြီး သင့်ရဲ့ **Windows Browser** မှာ ရိုက်ထည့်ပါ:

```
http://[WSL ရဲ့ IP Address]:31333
```

  * **ဥပမာ:** `http://172.19.0.4:31333`

**သင့်ရဲ့ Browser မှာ "Welcome to nginx\!" ဆိုတဲ့ စာသား ပေါ်လာပြီဆိုရင်၊ သင်ဟာ Kubernetes Deployments, Pods, နဲ့ Services (Networking) ကို အောင်မြင်စွာ လက်တွေ့လုပ်ဆောင်နိုင်ပါပြီ။**